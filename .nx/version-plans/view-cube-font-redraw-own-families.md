---
three-viewport-gizmo: patch
---

The labels redraw for a web font only when a face of a family they name has loaded since they were drawn, so a stylesheet change no longer redraws the gizmo. WebKit fires `document.fonts` `loading`, naming no face, whenever a page adds or removes a `<style>`, and every such event redrew the labels and dispatched `invalidate` a frame later, so a render-on-demand host drew a frame for nothing. Loads of families the labels do not name, and unquoted generic families such as `sans-serif`, which name no face, are ignored too; family names are compared unquoted and without case. A label drawn before its web font arrives is still redrawn once when it does, in every engine, now also on a `loadingdone` that names the face; `dispose()` removes both listeners.
