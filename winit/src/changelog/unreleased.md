The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

The sections should follow the order `Added`, `Changed`, `Deprecated`,
`Removed`, and `Fixed`.

Platform specific changed should be added to the end of the section and grouped
by platform name. Common API additions should have `, implemented` at the end
for platforms where the API was initially implemented. See the following example
on how to add them:

```md
### Added

- Add `Window::turbo()`, implemented on X11, Wayland, and Web.
- On X11, add `Window::some_rare_api`.
- On X11, add `Window::even_more_rare_api`.
- On Wayland, add `Window::common_api`.
- On Windows, add `Window::some_rare_api`.
```

When the change requires non-trivial amount of work for users to comply
with it, the migration guide should be added below the entry, like:

```md
- Deprecate `Window` creation outside of `EventLoop::run`

  This was done to simply migration in the future. Consider the
  following code:

  // Code snippet.

  To migrate it we should do X, Y, and then Z, for example:

  // Code snippet.

```

The migration guide could reference other migration examples in the current
changelog entry.

### Changed

- Bump MSRV from `1.86` to `1.88`.

### Fixed

- On macOS, fix `ActiveEventLoop::start_drag` starting a drag that never runs, after which the next call panicked.
- On Wayland, fix minimum and maximum size hints being off by the client-side decoration borders, and being lost when toggling `Window::set_resizable`.
- On Wayland, fix sizes with resize increments not being the minimum surface size plus whole increments, including when an interactive resize ends, and a panic on a zero increment.
- On Wayland, fix tokens from `Window::request_activation_token` not raising the window they are passed to, because they carried no input serial.
- On Windows, fix the event loop's hidden window being destroyed by a `WM_CLOSE` from another program, after which `EventLoopProxy::wake_up` did nothing and calling `Window` methods such as `set_maximized` from another thread panicked.
- On X11, avoid panicking when querying the position or size of a destroyed window.
- On Windows, fix a panic when a dead key's `WM_DEADCHAR` arrives after its key press was already dispatched.

## Unreleased

### Added

- Add `ActiveEventLoop::clipboard` and `ActiveEventLoop::set_clipboard` for
  interacting with the system clipboard through the data transfer API,
  implemented on Wayland, X11, macOS and Windows.
- Add `ActiveEventLoop::primary_selection_ext` for interacting with
  the primary selection through the data transfer API on Wayland and X11.
- Add `EventLoop::from_backend`, `backend`, `backend_mut`, and `into_backend` to support external `EventLoopProvider` implementations.
- Add `pump_events_ext`, `run_on_demand_ext`, `into_register`, `into_never_return`, and (on Unix) `as_fd_ext` to `EventLoop` and `EventLoopProvider`.
- Add `WindowType::Dialog` and `WindowAttributes::with_modal()`, implemented on Wayland, Windows and macOS. On Wayland, a normal window with the same parent is created if the compositor lacks `xdg-dialog-v1`.

### Changed

- Make `EventLoopProvider`, `EventLoopExtPumpEvents`, `EventLoopExtRunOnDemand`, `EventLoopExtRegister`, and `EventLoopExtNeverReturn` `dyn`-compatible, and change `EventLoop::run_app` to accept `Box<dyn ApplicationHandler>`.
- On Wayland, a window created with a parent window now calls `xdg_toplevel.set_parent` with that
  parent, and is closed together with its parent: it receives `WindowEvent::Destroyed` and no
  further events. The window stays visible until the application drops it, and so does its parent,
  which is only destroyed once all its child windows and popups have been dropped.
- On Wayland, creating a window whose parent is not a Wayland window, not a window created by the
  same event loop, or a popup now fails with `CreateWindowError::InvalidAttribute`. Previously,
  the parent was silently ignored.

### Removed

- Remove `AsFd` and `AsRawFd` implementations on `EventLoop` (use `EventLoop::as_fd_ext` instead), and remove direct `EventLoopExtPumpEvents`, `EventLoopExtRunOnDemand`, `EventLoopExtRegister`, and `EventLoopExtNeverReturn` implementations on `EventLoop` (use the corresponding `*_ext` / `into_*` methods instead).

### Fixed

- Fix `RgbaIcon::new` and `CustomCursorSource::from_rgba` rejecting every valid
  RGBA buffer.
- On macOS, fix text selected from the Character Viewer not producing an IME commit.
- On Windows, fix a crash occurring when trying to create a DXGI surface on a window that is both fullscreen and always on top.
- On Wayland, use the touch serial for `Window::drag_window`, `Window::drag_resize_window` and `Window::show_window_menu` when the interaction was started by touch.
- On Windows, fix a crash when moving a window that owns windows not created by winit, such as native dialogs or application helper windows.
- On macOS, deliver `EventLoopProxy::wake_up` and queued window events after the current event handler returns when a nested run loop (a modal, a library spinning the loop while it waits) reaches them mid-event, instead of panicking on re-entrancy.
- On Windows, avoid overflow when negating minimum mouse-wheel deltas.
- On Windows, fix IME preedit cursor offsets around surrogate pairs when no
  target clause is selected.
- On X11, reset the drag and drop state when a drag operation ends. A later drag no longer reuses the state of a previous drag.
- On Wayland, fix the text input being destroyed whenever a seat capability changed. This made IME input stop working in already-running applications after the seat's capabilities were updated.
- On Wayland, fix a panic when a popup is dropped before its queued compositor
  updates are processed.
- On macOS, forward mouse click events to AppKit. This makes IME semantics more similar to native macOS applications, particularly when an IME is clicked out of.
- On macOS, discard the input method's marked text when IME is disabled, so an unfinished composition is not resumed (and committed again) when IME is re-enabled.
- On Windows, fix a deadlock when an input method answered an IME request with a composition message while the request still held the window state lock.
- On macOS, hide the empty toolbar behind a unified titlebar with the menu bar in native fullscreen, instead of keeping it and the window controls over the content.

### Added

- Add `WindowEvent::MouseWheel::source: ScrollSource`, telling a mouse wheel from fingers on a touchpad from system-driven momentum scrolling, implemented on macOS and Wayland.
- On macOS, add `WindowAttributesMacOS::with_mouse_down_can_move_window`. Set to `false`, the content view keeps every mouse down to itself, so a press on content under a transparent titlebar no longer moves the window before the application sees it.
- On macOS, add `WindowExtMacOS::set_unified_titlebar_compact` and `WindowAttributesMacOS::with_unified_titlebar_compact`, the unified titlebar with the compact toolbar style.

### Changed

- No longer send an empty `Ime::Preedit` before `Ime::Commit`.
- Removed the `url` dependency from `winit-core`, along with `SendData::from_file_paths`,
  `TypedData::try_as_file_paths` and `impl From<Vec<url::Url>> for SendData`. Use `SendData::Uris`
  / `TypedData::try_as_uris` with `file:` URIs instead.
- On Wayland, fix text not being copied to some application due to missing some mime types.
- On macOS, fix SVGs not working with data transfer APIs.
- On Windows, fix SVGs not working with data transfer APIs.
- On Windows, fix incorrect detection of the system theme.
- Add `EventTime` and `WindowEvent::event_time()`, implemented on Android, iOS, macOS, Wayland,
  Web, Windows, and X11.
- Add `HistoricalMoveEvent`, reported in `WindowEvent::PointerMoved::history`.

### Changed

- Add an `event_time: Option<EventTime>` field to the `WindowEvent` variants `KeyboardInput`,
  `PointerMoved`, `PointerEntered`, `PointerLeft`, `MouseWheel`, `PointerButton`, `HoldGesture`,
  `PinchGesture`, `PanGesture`, `DoubleTapGesture`, `RotationGesture` and `TouchpadPressure`. It
  holds the time at which the input occurred. The time has no fixed origin, so it can only be
  compared with other event times from the same event loop.
  To get the time of any event without matching on it, use `WindowEvent::event_time()`.
- Add a `history: Vec<HistoricalMoveEvent>` field to `WindowEvent::PointerMoved`. It holds the
  intermediate samples that the platform coalesced into the event, ordered from oldest to newest.
  It doesn't include the event's own sample. It is filled on Android, iOS and Web, and is empty on
  other platforms.
- On Web, coalesced pointer samples from `getCoalescedEvents()` are now reported in
  `WindowEvent::PointerMoved::history`, instead of as separate `WindowEvent::PointerMoved` events.
