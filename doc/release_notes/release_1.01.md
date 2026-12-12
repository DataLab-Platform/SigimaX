# Version 1.1 #

## SigimaX Version 1.1.3 ##

### Requirements ###

* **PlotPyStack**:
  * guidata 3.17.4 or later is required: an application based on the SigimaX main window no longer closes abruptly when a warning or any other output is written to its internal console while a plot is being drawn (e.g. with the signal statistics tool), and the HDF5 browser shows arrays containing infinite values without warnings.
  * PlotPy 2.13.0 or later is required: the signal statistics tool shows the distance between its cursors, whatever the signals, and no longer emits warnings when its range contains no sample.

### Fixes ###

* Images containing infinite values but no NaN value, e.g. the result of a division by an image containing zeros, are now displayed: as in images containing NaN values, these values are replaced by 0 for display (fixes [Issue #87](https://github.com/DataLab-Platform/SigimaX/issues/87)).

## SigimaX Version 1.1.2 ##

### Requirements ###

* **DataLab-Platform**:
  * Sigima 1.4.2 or later is required so that a signal ROI's displayed bounds match its first and last selected samples on both increasing and decreasing axes.
* **Third-party**:
  * PyQt5 5.15.10 or later is required: it avoids main-window startup crashes on Python 3.14 seen with versions 5.15.6 to 5.15.9.
  * psutil 5.9.0 or later is required: it provides CPython 3.10 wheels for Windows and Linux x86-64, avoiding local C-extension builds on these platforms.
  * setuptools 77.0.3 or later is required to build the package using its PEP 639 license metadata (fixes [Issue #81](https://github.com/DataLab-Platform/SigimaX/issues/81)).

### Fixes ###

* Dragging an index-based signal ROI now preserves its sample count, even at the ends of the signal. A single-sample ROI can be moved by dragging its line away from the endpoint marker; the marker still resizes the ROI (fixes [Issue #83](https://github.com/DataLab-Platform/SigimaX/issues/83)).
* Signal ROIs are now correctly aligned on signals with uncertainty rows.

## SigimaX Version 1.1.1 ##

### Changes ###

* Each GitHub release now provides the wheel, the source archive and a `SHA256SUMS` checksums file, identical to the files published on PyPI, with build provenance attestations that can be checked with `gh attestation verify` (these files were missing from the v1.1.0 release)
* Release candidates (`vX.Y.Z-rcN`) are now published on TestPyPI, so that they can be tested before the final release

### Fixes ###

* The remote-control widget example no longer tries to use the connection after it is cancelled, and the workspace example clarifies which HDF5 hooks it implements (fixes [Issue #78](https://github.com/DataLab-Platform/SigimaX/issues/78)).
* `--version` now shows the active application's name and version instead of option objects (fixes [Issue #74](https://github.com/DataLab-Platform/SigimaX/issues/74)).

## SigimaX Version 1.1.0 ##

### Requirements ###

* **DataLab-Platform**:
  * Sigima 1.4.0 or later is required: the HDF5 import modules use its experimental-source API, integer conversions use its precision-preserving converter, and the tooltips of rectangular ROIs use its pixel-range conversions.
* **PlotPyStack**:
  * guidata 3.17.2 or later is required: the splash screen and the watermark of empty plots use its `get_pixmap` function to show high-resolution images on high-DPI displays, and it gives every window a title bar following the color theme on Windows (closes [Issue #60](https://github.com/DataLab-Platform/SigimaX/issues/60)).
  * PlotPy 2.12.1 or later is required: auto downsampling of signals relies on its min/max downsampling, which keeps narrow peaks and the envelope of noisy signals.
* **Third-party**:
  * Python 3.10 or later is now required. Python 3.9 users must keep an earlier compatible release.
  * hdf5plugin 4.0 or later is required, for the HDF5 compression filters of detector data.

### PlotPy adapters ###

* PlotPy annotations created or edited through SigimaX are now stored with
  Sigima's renderer-independent annotation model, so they may be displayed by
  other supported visualization backends without carrying PlotPy-specific
  serialization data.
* Existing PlotPy annotations remain readable without modifying the source
  object. Supported annotations are migrated when an edit is accepted, while
  malformed, unknown, or partially supported payloads are preserved unchanged.
* Canonical annotation identifiers, metadata, extensions, and persistent lock
  state are preserved across PlotPy editing round trips. Application-specific
  opaque annotation entries continue to coexist with graphical annotations.
* The tooltip of a rectangular ROI defined in pixel indices now shows the pixels selected by the ROI, i.e. those whose centers lie inside the rectangle: the corners of the rectangle were rounded to the nearest pixel indices, which could show a selection shifted by one pixel once the rectangle had been moved.
* ROIs edited in a ROI editor now keep their coordinate system and their inverse logic (closes [Issue #51](https://github.com/DataLab-Platform/SigimaX/issues/51)): ROIs defined in pixel indices were converted to physical coordinates, and the inverse logic of image ROIs was lost, even when set in the coordinates dialog of the editor. A plot item made from a ROI (`to_plot_item`) gives back this ROI if it was not moved (`from_plot_item`, `plotitem_to_singleroi`); once moved, coordinates in indices are converted with the object, following the ROI rules (e.g. the pixels whose centers lie inside a rectangle).
* Auto downsampling of signals now starts as soon as a signal has more points than the maximum number of points set by the `sig_autodownsampling_maxpoints` option, and draws at most this number of points (closes [Issue #30](https://github.com/DataLab-Platform/SigimaX/issues/30)). It only started above 5 times this number (500 000 points with the default value of 100 000), so that signals of a few hundred thousand points were drawn in full and slowed down the display, and it could draw up to 20 % more points than the maximum. A change of this option is now also applied to curves which were already downsampled.

### Curve styles ###

* Curves are easier to read (closes [Issue #28](https://github.com/DataLab-Platform/SigimaX/issues/28)):
  * Automatic curve colors now have a contrast ratio of at least 3:1 against both the light and the dark plot backgrounds: several colors of the former palette (orange, pink, yellow-green, cyan) were pale on a white background, and the gray curve color could not be told apart from the grid.
  * Automatic line styles now alternate only between solid and dashed lines: dash-dot and dash-dot-dot lines, which drew only half of the curve with thin lines, are no longer used.
  * The plot grid now uses discreet solid lines, adapted to the color theme, instead of gray dotted lines competing with dashed curves. The grid is now also updated after a color theme change.
* Automatic curve styles are no longer stored in signal metadata: only a color or a line style chosen by the user is stored, and then always restored, whatever its value. `CurveStyles.is_legacy_automatic` recognizes the colors and line styles that earlier versions stored from their automatic style cycle, so that applications may convert the data saved by these versions when loading them.
* Making a plot item from an existing one (`make_item(update_from=...)`) keeps its style instead of using the next style of the cycle, so that dialogs showing a signal no longer shift the styles of the next curves.
* New `CurveStyles` methods: `style_at` returns the automatic style at a given position, `set_automatic_style`, `get_automatic_style`, `has_automatic_style` and `restore_automatic_style` manage the automatic style of a curve, and `is_legacy_automatic` recognizes the styles stored by earlier versions.
* Like automatic styles, the configured line width of curves (`sig_linewidth` option) is no longer stored in signal metadata: only a line width chosen by the user is stored (`LINE_WIDTH_KEY` entry). Once stored, the line width of every curve was restored instead of the configured one, so that curves made from saved data ignored changes of this option, and thick lines were no longer drawn with a width of 1.0 for curves with more points than the `sig_linewidth_perfs_threshold` option, which slowed down their display. A line width chosen by the user is also drawn with a width of 1.0 for such curves, and drawn again once the curve has fewer points. `apply_line_width` accepts the line width to apply, `clamp_line_width` returns the line width drawn for a curve, and `chosen_line_width` the line width to store.

### Main window ###

* With Qt 5, the dock widget sizes saved on exit are now restored at startup: the window is sized and laid out before its state is restored, so tabified docks no longer shrink to the default window size and leave the extra width to the central widget.
* Closing the main window (unless it is only hidden, see `hide_on_close`) now releases it as the instance returned by `get_instance`, which creates a new window afterwards: the closed window, with its widgets and data, is no longer kept in memory until another main window is created.
* The File and View menus are now rebuilt each time they are shown: each opening added separators to them, and actions no longer returned by `_get_file_menu_actions` or `_get_view_menu_actions` stayed in the menu (closes [Issue #39](https://github.com/DataLab-Platform/SigimaX/issues/39)).
* The memory status of the status bar is no longer updated once the main window is closed: its timer kept running every 2 seconds. `BaseStatus.stop_updates` stops the updates of status bar widgets (closes [Issue #46](https://github.com/DataLab-Platform/SigimaX/issues/46)).
* An invalid saved window state (`window_state` option, e.g. in a configuration file edited by hand) is now ignored, and the window starts with its default layout: the main window could not be created (closes [Issue #49](https://github.com/DataLab-Platform/SigimaX/issues/49)).
* Disabling the `show_console_on_error` option now stops showing the console on errors: with PyQt5, when the option was enabled at startup, the console was still shown on errors until the application was restarted (closes [Issue #47](https://github.com/DataLab-Platform/SigimaX/issues/47)).
* Log file options (`traceback_log_path`, `faulthandler_log_path`) which are not a bare file name (e.g. a full path in a configuration file edited by hand) are now ignored when loaded, so that the default log files are used: the application could not start (closes [Issue #48](https://github.com/DataLab-Platform/SigimaX/issues/48)).
* Invalid option values, option files that cannot be read and the fallback to the home directory when the configuration directory cannot be determined are now reported with a `UserWarning`, which applications may show or log (e.g. with `logging.captureWarnings`): they were only printed to the standard output, or not reported (closes [Issue #50](https://github.com/DataLab-Platform/SigimaX/issues/50)).

### High-DPI displays ###

* The splash screen and the watermark of empty plots are no longer blurry with a display scaling greater than 100% (e.g. 125%): when their image has a `@2x` high-resolution variant (e.g. `splash@2x.png` next to `splash.png`), it is used to display them at the resolution of the screen instead of upscaling the image. The fallback splash screen, shown when no image is available, is also drawn at the resolution of the screen.

### Icons ###

* The HDF5 browser icons of signals, images, arrays and scalars, and the icon of the memory status widget, are now provided by SigimaX: they were provided by DataLab only, so that other applications showed "not found" icons instead.
* Since the icons of guidata and PlotPy are SVG files, some of them share their names with SigimaX icons (`apply.svg`, `image.svg`): SigimaX now designates these icons explicitly (e.g. `"sigimax:apply.svg"`), as supported by guidata 3.17.1, so that its widgets keep their icons (closes [Issue #54](https://github.com/DataLab-Platform/SigimaX/issues/54)).
* The "Open..." button of the HDF5 browser is no longer blurry with a display scaling greater than 100% (e.g. 150%): it showed the standard Qt folder icon, which only exists at 16 pixels on Windows, and now shows guidata's SVG folder icon (closes [Issue #56](https://github.com/DataLab-Platform/SigimaX/issues/56)).

### Plot widgets ###

* Like the splash screen image, the watermark image of empty plots (`watermark_image_path` option) may now be given by its name: the image is then looked up in the image paths registered with guidata (see `guidata.configtools.add_image_path`), and its `@2x` high-resolution variant is used on high-DPI displays.

### Qt helpers ###

* `block_signals` now restores the previous signal-blocking state of the widget and of its children instead of unblocking them unconditionally: nested blocking contexts and widgets already blocked by the caller keep their state.
* `sigimax_app_context` no longer schedules the unattended/screenshot close timer when the Qt event loop is not executed (`exec_loop=False`): the pending timer previously closed unrelated top-level widgets created later, such as the window of a subsequent test.
* Applications may now run operations whose errors are reported by the caller instead of being shown in a message box, e.g. requests of a remote control server (closes [Issue #62](https://github.com/DataLab-Platform/SigimaX/issues/62)): inside the new `errors_propagated_to_caller` context, `qt_try_loadsave_file` re-raises load and save errors, as it already did when running tests. The new `must_propagate_errors` function tells whether errors must be re-raised, so that applications may apply the same rule to their own error handling. Showing the error in a message box was useless for such a caller, which was not informed of the error, and crashed the application when it ran without display on Windows (`QT_QPA_PLATFORM=offscreen`), e.g. DataLab when a file loaded remotely could not be read.

### Dialogs ###

* The connection dialog (`ConnectionDialog`) now reports every error raised while connecting (timeout, unknown host...): only a refused connection was reported, and other errors left the dialog waiting until cancelled, or aborted the application with PyQt5's default exception hook.
* Cancelling the connection dialog while connecting no longer aborts the application: the dialog closes at once, and the connection attempt ends in the background, its result being ignored (closes [Issue #40](https://github.com/DataLab-Platform/SigimaX/issues/40)).
* Warning and error message boxes (`WarningErrorMessageBox`, `show_warning_error`) can now be shown without parent widget, titled with the application name: they raised an `AttributeError` instead of showing the message.
* The file and log viewers now read UTF-16 and UTF-32 files with a byte order mark, and Windows (cp1252) files, with their encoding (`read_text_file`): such files were shown with wrong characters, as they were decoded as latin1 (closes [Issue #43](https://github.com/DataLab-Platform/SigimaX/issues/43)).
* With the dark theme on Windows, all the SigimaX windows now have a dark title bar: the warning and error message boxes, the log viewer, the wizards, the object selection dialog and the floating dock widgets (e.g. the console) kept a white title bar, next to their dark content (requires guidata ≥ 3.17.2, closes [Issue #58](https://github.com/DataLab-Platform/SigimaX/issues/58)).

### Curve fitting dialogs ###

* Interactive fitting dialogs now show the formula of the fitted model below the fit parameters, and parameter labels show the symbols used in the formula (e.g. "Scale factor (x₀)"), so that the parameters stored in the fitted signal metadata can be related to the model. `guifit` accepts a new `formula` argument for this purpose. This closes [Issue #9](https://github.com/DataLab-Platform/SigimaX/issues/9).
* Polynomial and linear fit coefficients are now labelled `a`, `b`, `c`... as in the model formula and in the fitted signal metadata, instead of `c2`, `c1`, `c0`.
* The Planckian fit dialog starts from a curve matching the data peak (its initial amplitude was about 147 times too low on blackbody data in physical units), and its "width factor" is now labelled "temperature factor": for wavelengths in meters, the temperature is `h c σ / (5 k_B x₀)`.
* The exponential fit dialog now evaluates the same model as Sigima, and its rate slider covers short time constants whatever the X unit (e.g. 1 ms with X in seconds).
* Interactive fitting dialogs now open even when their initial automatic fit fails, e.g. on a signal with fewer points than the model parameters: the dialog shows the initial parameter values, which may be adjusted manually. Such a failure used to raise an error, and the dialog was not shown. This closes [Issue #26](https://github.com/DataLab-Platform/SigimaX/issues/26).

### HDF5 import ###

* Browsing an HDF5 file no longer reads its numeric datasets entirely just to classify them: generic nodes are classified and described from the dataset shape and data type, and value previews read only the first elements (`TEXT_PREVIEW_MAX_ITEMS`). Compound datasets mixing numeric and string fields are checked on their first records only. Full data is read when creating an imported object or an undecimated graphical preview.
* The HDF5 browser reads previews in a worker thread, so that it stays responsive while a large dataset is read: only the last selected node is shown, the previews of nodes selected meanwhile are not read, selecting a node that cannot be previewed (a group, for example) clears the preview, and closing a file or the browser dialog waits for the preview being read (imported objects are then read without concurrent access to the file). Ordinary 1D arrays and 2D images, NeXus and mapped objects with more than `PlotPreview.MAX_ITEMS` (2²⁴) elements are previewed with a step along each axis; the axes of NeXus images are still read entirely, to check that they are strictly monotonic as on import (they hold far fewer values than the image). Compound datasets and signals stored in 2D tables still use complete objects for graphical previews; this is not a universal memory bound.
* The HDF5 browser reads large previews in blocks of data (`READ_BLOCK_ITEMS`, 2¹⁸ elements), and the preview being read stops at the next block when another node is selected: h5py serializes the accesses to HDF5 files, so that the browser could freeze until the whole preview was read, when selecting the previewed node or another one. The `cancellable_reads` context of `sigimax.h5.utils` makes the dataset reads of a thread cancellable (closes [Issue #45](https://github.com/DataLab-Platform/SigimaX/issues/45)).
* Numeric datasets with three dimensions or more (image stacks, spectral cubes...) are now listed in the HDF5 browser, with their shape and type, and imported through a view: one signal or image per frame. When such a dataset (or NeXus signal) is selected, a view selector proposes the displayed axes (images of two axes, or signals along one axis), the axis along which frames are taken with their first, last and step, and the index of the other axes; the first frame is previewed, and the frames are imported once "Import these frames" is checked, the browser asking for confirmation beyond `MAX_FRAMES_WITHOUT_CONFIRMATION` (100) frames before creating them. The default view follows the NeXus `interpretation` of the signal (`spectrum`: signals along the last axis, `rgba-image`: one image per channel, otherwise images of the last two axes). Frames of NeXus signals keep the axes of their displayed dimensions, and their title and origin give the frame indices and the coordinates of the frame along the other axes. Developers set views with `NDView`, `default_view` and `set_view`, `expand_views` replaces a node by the nodes of its frames and `count_frames` counts them without creating them (`sigimax.h5.views`); `read_selection` reads only the selected elements (`NDSelection`: displayed axes, possibly transposed, and an index along each other axis).
* NeXus `NXdata` groups are shown as single nodes, imported as a signal (1D) or an image (2D) with their axes, units, labels and, for signals, uncertainties: `@signal`/`@axes` attributes with `@<axis>_indices`, legacy `signal`/`axes` dataset attributes, bin edges converted to bin centers, non-uniform image axes. Image axes deviating from even spacing by at most 2.5 units in the last place of their data type (`UNIFORM_AXIS_TOLERANCE`) are imported as uniform coordinates, so that evenly spaced `float32` axes are recognized, and their maximum deviation is recorded among the conversions; other image axes keep their stored coordinates. Decreasing image axes are reversed with the image. Invalid axes (axis count differing from the signal rank, axes designating a missing or already described dimension, axes not holding real numbers, image axes not strictly monotonic) are reported instead of being guessed. Imported objects record their origin in the `experimental_source` metadata entry (file, group, signal and axes, `"."` for a dimension without axis, conversions, and the title, start and end times of the entry). `.nxs` and `.nx5` files are proposed in HDF5 file dialogs.
* The axes of NeXus images are not read while browsing: an image whose axis is not strictly monotonic is shown as not importable in the HDF5 browser (it can no longer be checked, and the problem is given in its description) once its preview or its import has read this axis. It was listed as importable, and the error was only reported when it was previewed or imported (closes [Issue #42](https://github.com/DataLab-Platform/SigimaX/issues/42)).
* NeXus files written with the legacy conventions (e.g. scans of synchrotron SOLEIL) are imported with their axes: without `@axes`, the `axis` attribute of axis datasets gives the dimension they describe (from 1), the dataset with the lowest `primary` attribute being preferred, and an axis applies to the dimensions whose size fits. The other signals of an `NXdata` group (`@auxiliary_signals` attribute, or datasets having a legacy `signal` attribute, as counters and detectors of a scan) are shown as nodes of their own, with the axes that fit their dimensions: for example, a 1D counter is a signal versus the scanned motor, a detector writing a spectrum per point is an image with the motor along Y, and a detector writing an image per point is a stack of images, one per motor position.
* The HDF5 browser selects and expands the default `NXdata` group of a NeXus file (`@default` attributes of the file and of its entry) when the file is opened (`default_nxdata_path`).
* Compressed detector data (bitshuffle/LZ4 of Eiger detectors, Blosc, Zstandard...) is now read: SigimaX requires hdf5plugin, which provides these HDF5 filters. Datasets compressed with a filter that is still unavailable are reported in the browser (filter name and number) instead of failing when read.
* Files that do not designate their data with suitable `NXdata` groups (no axes, several counters...) can be described by declarative data mappings (`sigimax.h5.mapping`): JSON-compatible descriptions of the signals and images of the groups having given attributes and paths, with their axes, uncertainties, labels and units, and a name pattern to repeat an object for each counter of a scan. The `axes` of a mapped object describe its first dimensions, the following ones having no axis, so that one pattern applies to counters, spectra and images of a scan, with the scan axis first. Mapped objects are shown as extra nodes of the HDF5 browser and record the mapping in their `experimental_source`. Applications and plugins register mappings with `register_mapping` (and `unregister_mapping`); `NodeFactory.add_children_provider` lets them add such extra nodes. Blank units and labels are now ignored.
* Dataset attributes with more than `MAX_ATTRIBUTE_ITEMS` (10 000) values are no longer copied to object metadata.
* Images with unsigned 32-bit values above 2 147 483 647 are no longer clipped to `int32`: they are converted with Sigima's converter, which keeps every value exactly with Sigima ≥ 1.4.0. `BaseNode.uint32_wng` is kept for compatibility and is always `False`.
* 1D datasets of single-precision complex numbers (`complex64`) are now imported as complex signals: only their real part was kept (with a `ComplexWarning`). Integer signals beyond 2⁵³ now emit Sigima's precision warning instead of being rounded silently, and 2D tables with complex X values or uncertainties are reported as unsupported instead of being truncated.
* `NodeFactory.unregister` removes a node class and its post triggers, so that an application plugin can remove the node classes it registered when it is unloaded.
* Files containing broken links (soft links to a missing object, or external links to a missing file, as in synchrotron master files whose detector files are not available) can now be opened: the broken links are skipped with a warning in the console, instead of preventing the whole file from being browsed or imported.
* Files containing a link back to a parent group (a group linked into itself or into one of its subgroups) can now be opened: such links are skipped with a warning in the console, instead of raising a `RecursionError`. Other aliases of a group or dataset are still shown at each of their paths, and the HDF5 file is now closed when its tree cannot be built.
* Datasets and groups reached through an external link (as the detector data of synchrotron master files, when the detector files are available) are now listed and imported at their path in the opened file. They were looked up at their path in the file holding them: they were then skipped with a warning in the console, or the data of another dataset of the opened file, found at that path, was imported instead. Node ids, the `HDF5Dataset` metadata and the `entry` of the `experimental_source` of imported objects are paths in the opened file, given by the new `BaseNode.h5path` attribute (`dset.name` is the path of the object in its own file).
* Datasets holding a single row of values (e.g. a single scan stored as a 1 × N array) are now imported and previewed as signals: they were classified as signals, but skipped without message when imported.
* The "Show array" button of the HDF5 browser no longer raises an error when the current node is not an array (e.g. once another node has been selected with the keyboard), and it is disabled once the file is closed ([Issue #44](https://github.com/DataLab-Platform/SigimaX/issues/44)).
* HDF5 files whose name contains a comma can now be opened with `open_h5_files`: the comma was taken for the separator between a file name and the name of a dataset to import (`"file,dataset"`). A selector naming an existing file is now a file name, and the file name of a dataset selector may contain commas when it names an existing file (`split_h5_file_selector`). Selectors are now checked before `_on_h5_open_requested` is called, so that an invalid request is no longer notified (e.g. recorded in an application history) before failing.
* Datasets that cannot be read (truncated or corrupted file, missing external data file, read error on a network drive...) are now reported with their path when they are previewed, shown with "Show array" or imported: signals were skipped without message, and images were reported with an unrelated error ("Input must be a numpy ndarray"). Files containing such datasets can now be opened in the HDF5 browser, which shows their value as `<unreadable data>`, and the main window (`browse_h5_files`, `import_all_from_h5_file`) imports the readable datasets, then reports all the others in a single message instead of one message per dataset (closes [Issue #41](https://github.com/DataLab-Platform/SigimaX/issues/41)).
* Signals stored in a 2D table of complex numbers, whose X values would be complex, are now shown as not supported in the HDF5 browser: they could be checked, then were skipped without message when imported.

See the [HDF5 guide](../user_guide/hdf5_workspace.rst) for a complete JSON mapping and registration example, NeXus import limits and multidimensional selection examples.