# Splash ceremony posture — eave (macOS)

eave is a menu-bar / cursor utility: it has no main window at cold start. The
app's first surface is the menu bar extra itself, which must appear instantly —
a splash ceremony in front of a utility whose entire job is to be fast and
invisible would be an anti-pattern, not a brand moment.

Per the creation-standard splash ceremony v2 (macOS first-frame ceremony with
recorded-skip allowed), the skip is recorded here:

- No splash screen, by design, for the menu bar surface
- The first-frame continuity rule still applies to any windowed surface the
  app opens (settings, panels): they open directly with content, no branded
  interstitial
- Haptic tick: not applicable — there is no entrance ceremony to punctuate,
  and macOS haptics are trackpad-only hardware feedback

If eave ever gains a windowed cold-start surface (onboarding, main window),
this posture must be revisited and the ceremony implemented per spec.
