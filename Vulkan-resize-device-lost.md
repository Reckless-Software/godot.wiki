# Vulkan: resizing the window loses the GPU device (separate rendering thread)

Fixed in our fork as **rr-4**, commit `e7494fe477` "Vulkan: keep the swap chain size on the rendering thread" on `rr/4.7.2`. **Not submitted upstream:** Godot's contribution rules don't accept AI-authored code or AI-written issue text, and this analysis and fix were written by Claude (an AI). A person who wants to report it upstream should do so in their own words; this page is the evidence.

## Symptom

- **Where:** Windows, Forward+ (Vulkan), with `rendering/driver/threads/thread_model = 2` (separate rendering thread).
- **What:** resizing the window, horizontally or vertically, by script or by dragging an edge, kills the process. Often within the first second.
- **Log:** `print_lost_device_info` breadcrumbs ("Vulkan device was lost"): `vkQueueSubmit` returned `VK_ERROR_DEVICE_LOST`.
- **NVIDIA side:** the System event log shows `nvlddmkm` Event 13 "Graphics Exception on GPC n: **WIDTH CT Violation**", then Event 153 (GPU reset). The GPU wrote past the width of a colour target.
- **Crash site:** on NVIDIA driver 32.0.16.2140 the process often dies with an access violation inside `vkGetDeviceFaultInfoEXT`, called from `RenderingDeviceDriverVulkan::on_device_lost`. That's a separate driver bug, a null read at +0x168; the process would exit either way.
- **Seen on:** RTX 4070 Ti, driver 32.0.16.2140, Windows 10 19045.

## Reproduction (stock Godot 4.7.2-stable, official build)

A minimal project: `project.godot` with

```ini
[display]
window/size/viewport_width=1024
window/size/viewport_height=640
window/vsync/vsync_mode=0

[rendering]
renderer/rendering_method="forward_plus"
rendering_device/driver.windows="vulkan"
driver/threads/thread_model=2
```

and a `main.tscn` whose root `Node3D` runs this script. It draws a few meshes and labels with fresh glyphs each frame, and resizes the window from script:

```gdscript
extends Node3D

# Draws a few meshes and changing text every frame, and optionally resizes the
# window from script. User arguments (after `--`):
#   --mode=none|h|v|both   script resize driver (default none: an external driver resizes)
#   --seconds=N            quit after N seconds (default 30)
#   --startup-burst        resize 30 times in the first frames (like a saved-size restore at launch)
# Prints "REPRO alive <s> frames=<n> resizes=<n> size=<w>x<h>" each second and
# "REPRO done" before a clean quit.

var mode = "none"
var seconds = 30.0
var startup_burst = false
var elapsed = 0.0
var frames = 0
var resizes = 0
var next_report = 1.0
var labels = []
var meshes = []
var rng = RandomNumberGenerator.new()

func _ready():
	for arg in OS.get_cmdline_user_args():
		if arg.begins_with("--mode="): mode = arg.get_slice("=", 1)
		elif arg.begins_with("--seconds="): seconds = float(arg.get_slice("=", 1))
		elif arg == "--startup-burst": startup_burst = true
	print("REPRO start mode=%s seconds=%s renderer=%s driver=%s thread_model=%s" % [mode, seconds,
		ProjectSettings.get_setting("rendering/renderer/rendering_method"),
		RenderingServer.get_current_rendering_driver_name(),
		ProjectSettings.get_setting("rendering/driver/threads/thread_model")])
	DisplayServer.window_set_title("repro-365")
	var camera = Camera3D.new()
	camera.position = Vector3(0, 2, 8)
	add_child(camera)
	camera.look_at(Vector3.ZERO)
	var light = DirectionalLight3D.new()
	light.rotation_degrees = Vector3(-50, 30, 0)
	light.shadow_enabled = true
	add_child(light)
	for i in 12:
		var mesh = MeshInstance3D.new()
		mesh.mesh = [BoxMesh.new(), SphereMesh.new(), TorusMesh.new()][i % 3]
		var material = StandardMaterial3D.new()
		material.albedo_color = Color.from_hsv(i / 12.0, 0.7, 0.9)
		mesh.material_override = material
		mesh.position = Vector3((i % 4) * 2.5 - 3.75, (i / 4) * 2.0 - 2.0, 0)
		add_child(mesh)
		meshes.append(mesh)
	var layer = CanvasLayer.new()
	add_child(layer)
	for i in 6:
		var label = Label.new()
		label.position = Vector2(10, 10 + i * 40)
		label.add_theme_font_size_override("font_size", 14 + i * 7)
		layer.add_child(label)
		labels.append(label)
	if startup_burst:
		for i in 30:
			_resize_step()

func _process(delta):
	elapsed += delta
	frames += 1
	for i in meshes.size():
		meshes[i].rotate_y(delta * (0.5 + i * 0.1))
	# New glyphs (random code points, growing sizes) make the text server create
	# glyph textures on the main thread, as in the crash dumps.
	for i in labels.size():
		var text = "frame %d " % frames
		for c in 8:
			text += char(0x21 + rng.randi_range(0, 0x24F))
		labels[i].text = text
		labels[i].add_theme_font_size_override("font_size", 14 + i * 7 + (frames / 30) % 40)
	if mode != "none":
		_resize_step()
	if elapsed >= next_report:
		next_report += 1.0
		var size = DisplayServer.window_get_size()
		print("REPRO alive %d frames=%d resizes=%d size=%dx%d" % [int(elapsed), frames, resizes, size.x, size.y])
	if elapsed >= seconds:
		print("REPRO done frames=%d resizes=%d" % [frames, resizes])
		get_tree().quit()

func _resize_step():
	var size = DisplayServer.window_get_size()
	var w = rng.randi_range(320, 1400)
	var h = rng.randi_range(240, 900)
	match mode:
		"h": size.x = w
		"v": size.y = h
		_: size = Vector2i(w, h)
	DisplayServer.window_set_size(size)
	resizes += 1
```

Run: `Godot_v4.7.2-stable_win64.exe --path <project> -- --mode=h --seconds=10` (also `--mode=v`, `--mode=both`).

| Engine | Configuration | Resize | Result |
| --- | --- | --- | --- |
| stock 4.7.2 | Forward+, separate thread | script h / v / both | **9 of 9 device lost**, each within ~1 s |
| stock 4.7.2 | Forward+, separate thread | external SetWindowPos / real edge drag | 2 of 4 device lost |
| stock 4.7.2 | Forward+, `thread_model = 1` (Safe) | script h / v / both | 6 of 6 clean |
| rr-2 (our previous fork build) | Forward+, separate thread | script h / v | 4 of 4 device lost |
| **rr-4** (this fix) | Forward+, separate thread | script and external, all directions | **21 of 21 clean** (editor build); exported on the rr-4 release template: 10 of 10 clean |

Compatibility (OpenGL) with the separate thread didn't lose the device. On stock it twice crashed with an unrelated text-server `cowdata` index error, which our fork fixes separately.

## Cause

With the separate rendering thread, two threads share `RenderingContextDriverVulkan::Surface`'s size fields with no synchronisation.

- **Main thread (display server):** `WM_WINDOWPOSCHANGED` → `rendering_context->window_set_size` → `RenderingContextDriverVulkan::surface_set_size` writes `surface->width`, `surface->height` and `needs_resize` directly.
- **Rendering thread:** `RenderingDeviceDriverVulkan::swap_chain_resize` creates the swap chain images at the surface's `currentExtent`. It creates the swap-chain framebuffers from `surface->width/height` (`fb_create_info.width = surface->width`), and at the end calls `surface_set_needs_resize(false)`.
- **Also the rendering thread:** `RenderingDevice::draw_list_begin_for_screen` takes the screen render area from `surface->width/height` every frame, after the image was acquired.

A main-thread write between those points gives framebuffers or a screen render area **larger than the swap chain images**. The GPU writes out of bounds (NVIDIA: WIDTH CT Violation), and the device is lost. The final `needs_resize = false` can also swallow a resize requested while the swap chain was being rebuilt, so the mismatch persists to the next frame.

Upstream `master` (checked December 2026) has the same `surface_set_size`, the same `fb_create_info.width = surface->width` and the same final `surface_set_needs_resize(false)`. D3D12 and Metal follow the same pattern; we changed only Vulkan.

## The fix (rr-4, `e7494fe477`)

Only the rendering thread writes the swap chain's size; the display server only records a request.

- `Surface` gains `requested_width` / `requested_height` and a `BinaryMutex resize_mutex`. `width` / `height` now mean the current swap chain's size.
- `surface_set_size()` stores the requested size and sets `needs_resize`, under the mutex. `surface_set_vsync_mode`, `surface_set_hdr_output_enabled` and `surface_set_needs_resize` / `surface_get_needs_resize` take the mutex too.
- New `surface_take_resize_request()` clears `needs_resize` and returns the requested size in one locked step.
- `swap_chain_resize()` takes the request first, before it reads the surface. It uses the requested size wherever the surface leaves the extent to the application (`currentExtent == 0xFFFFFFFF`). Then it sets `surface->width/height` to the extent it actually created, and builds the framebuffers from that `extent`. The final `surface_set_needs_resize(false)` is gone: a request that arrives mid-rebuild stays pending for the next acquire.

Three files changed, about 60 lines: `drivers/vulkan/rendering_context_driver_vulkan.{h,cpp}` and `drivers/vulkan/rendering_device_driver_vulkan.cpp`. It's a bug fix, not a trade-off: nothing is serialised beyond the size fields, and the separate rendering thread stays on.

## Also in rr-4

- **Upstream backport `5a4e2e8f18`** "Make RID_Owners threadsafe in the Dummy Renderer" (our commit `1ce46a9784`). It fixes a headless-only race: threaded resource loads creating textures at once logged `Parameter "t" is null` in `texture_2d_initialize` (dummy `texture_storage.h:85`) plus leaked `DummyTexture` RIDs. With 8 threads × 400 textures run headless, stock 4.7.2 logged it in 10 of 10 runs; rr-4 logged it in 0 of 10. The GL and Vulkan texture owners were already thread-safe.

## Not fixed here

- NVIDIA's access violation inside `vkGetDeviceFaultInfoEXT` after a device loss (driver 32.0.16.2140). That's a driver bug and only changes how the process dies.
- A separate crash on exit in `Main::cleanup`: a `WorkerThreadPool` task whose GDScript callable outlives GDScript. Tracked in the game repository.
