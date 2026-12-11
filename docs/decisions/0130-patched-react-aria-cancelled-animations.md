# 0130. A patch to React Aria for cancelled overlay animations

Status: accepted.

## Context

HeroUI was held at 3.2.6 for three monthly updates because 3.2.7, 3.2.8 and 3.2.9 each timed out
in one acceptance test, `test/e2e/spend.spec.ts` (NF-A1): the accessibility check waits for the
page to settle (`settled()` in `test/axe.ts`), and the alert picker's popover in the cap dialog
kept `data-entering="true"` for good.

Two changes meet there, and neither is in our code.

- Since react-aria 3.53.0, `useAnimation` (`utils/animation`) waits for an overlay's enter or exit
  animations with `Promise.all([...finished]).then(onEnd).catch(() => {})`. A cancelled animation
  rejects its `finished` promise, so `onEnd` never runs: an entering overlay keeps
  `data-entering`, an exiting one is never unmounted. 3.52 used `Promise.allSettled`. Reported as
  [adobe/react-spectrum#10772](https://github.com/adobe/react-spectrum/issues/10772); the fix,
  [#10783](https://github.com/adobe/react-spectrum/pull/10783), is not merged, and 3.54.0 still
  has the fault. `main` has run react-aria 3.53.1 since before this record, so the fault was
  already there, with nothing to set it off.
- Since HeroUI 3.2.7 (heroui-inc/heroui#6934), a popover's enter animation is a keyframe named
  after its placement (`heroui-overlay-enter-95-y` above the field, `-ny` below). 3.2.6 used one
  keyframe for every placement. When the placement flips while the popover is entering, the
  animation's name changes, and the browser cancels the running animation and starts another.

The picker opens above its field when its ten suggestions do not fit below. Typing within the
250ms enter animation narrows the list, the popover fits below and flips, the first animation is
cancelled, and react-aria never ends the entering state. From then on every flip replays the
enter animation, because the popover is still "entering". A person who types as soon as the list
opens gets the same; the test is only fast enough to do it every time.

`settled()` is right to wait: an overlay marked as entering is what it exists to catch.

## Decision

Extend the react-aria patch (ADR 0103, `patches/react-aria@<version>.patch`) with the change in
adobe/react-spectrum#10783, in the three builds the package ships: wait with
`Promise.allSettled`, and end the animation only if that run is still the current one.

No change to `settled()`, the test, or HeroUI's styles. Naming one keyframe for every placement
in `app.css` would hide this case and leave cancelled exit animations, which keep a closed
overlay in the page.

`test/e2e/spend.spec.ts` fails without the patch on HeroUI 3.2.7 or later, so an upgrade that
drops the patch without the fix fails the acceptance suite.

## Consequences

- HeroUI can move past 3.2.6.
- Every React Aria overlay ends its enter and exit states when an animation is cancelled, not
  just the alert picker.
- As with ADR 0103, pnpm refuses to install if the patch no longer applies. On a react-aria
  upgrade, check whether #10783 or another fix for #10772 has been released; if so, drop this
  part of the patch.
