# Website scope

- Work only in this website repository unless the user explicitly approves changes to other Nortica repositories.
- Use Nortica branding and Gruvbox blue/aqua palettes: storm blue `#83a598` on hard charcoal in dark mode, deep blue `#076678` on warm paper in light mode. Keep the standard light/dark toggle; do not restore the temporary palette selector. Keep artwork in `media/`, but display only the small top-left logo; do not add a large banner.
- Never rewrite, expand, polish or otherwise change the user's documentation content unless explicitly asked. Rebranding permits only the requested name/link substitutions, not prose, command or structural rewrites.
- Documentation, issue, source and download links belong to the Nortica-Linux organization. Debian upstream links are still appropriate for Debian itself.
- Verify commands, release asset names and config paths against the upstream Nortica repositories; do not invent release details.
- Never commit credentials, kubeconfigs, tokens, private keys, private logs or Kubernetes Secret manifests. This repository is public.
- Run a strict MkDocs build and `python3 tests/check_site.py <site-dir>` before publishing. On the authorized production node, run `./publish.sh` after changes and report failures. Do not attempt production deployment from CI or a contributor machine.
- Keep the old DebianZFS deployment untouched until explicitly instructed otherwise.

## Website style guide

- Preserve the author's voice exactly, including spelling, punctuation and jokes. Keep visual changes in `docs/assets/extra.css`. Leave Markdown, examples, link labels and page order alone unless the author specifically requests a content edit.
- Give the homepage heading room to wrap naturally. Keep the quote close to it and First Install as the primary action. Keep the logo in the header.
- Use the existing system font for reading and the code font for commands, version numbers and short technical labels. Keep body text at the Material default and line height near 1.75.
- Use the palette variables at the top of the stylesheet. Reserve primary blue for links, focus and primary actions. Use muted ink for secondary text. Check both themes when adding a color.
- Align sections to the same left edge. Use half-rem increments for spacing, thin rules between feature and release entries, and the shared surface and radius for wiki, shortcut and issue panels. Avoid gradients, floating shadows and decorative badges.
- Keep releases newest first with a monospace version column on wide screens. Let entries stack on phones. Keep download links individually focusable and command text selectable.
- Edit the existing component rule when a pattern changes. Check the home page, wiki, shortcuts and a long installation page at phone and desktop widths. Check keyboard focus, text selection and overflow before the build checks above.
