# Sheldon Axler's _Linear Algebra Done Right_ Unofficial Solutions Manual

[📄 Latest Build](https://blanketism.github.io/Axler-Solutions/axler-ladr-solutions.pdf)

An unofficial, community-driven LaTeX solutions manual for Sheldon Axler's _Linear Algebra Done Right_, Fourth Edition.

## How to Use

- Attempt each exercise on your own first.
- Focus on your methods and structure, not just the final answer.
- Compare your reasoning with the solution.
  If there are differences, try to understand why.

## Academic Integrity

This material is to be used responsibly:

- Do not submit these solutions as your own coursework.
- The write-ups are provided only to supplement understanding.
- Respect your instructor's policies regarding external reference material.
- This guide is unofficial and may contain errors.
  Verify each step yourself before relying on it.

## Repository Contents

- `.githooks/`: contains `prepare-commit-msg` for automated commit messages.
- `.github/workflows/`: contains the workflow that compiles the manual and deploys it to GitHub Pages.
- `exercises/`: solution files, organized by chapter and section.
- `exercises-alternate/`: alternate solutions to exercises, including those provided by community contributors.
- `extra-text/`: contains `preface.tex`, the introduction to the manual.
- `axler-ladr-solutions.tex`: main `.tex` file to be compiled.

## Building

The PDF is built automatically on every push to `main`.
To build the project locally, you will need the `.cls` and `.sty` files from [base-tex-files](https://github.com/blanketism/base-tex-files).

## Contributing

Corrections, suggestions, and improvements are more than welcome.
The main channels of communication are [Discord](https://discord.gg/qecQk37vfm), [Reddit](https://www.reddit.com/user/ansv9a8fdh3/), and GitHub [issues](https://github.com/blanketism/Axler-Solutions/issues) and [pull requests](https://github.com/blanketism/Axler-Solutions/pulls).
If you are going through GitHub:

- For issues, title the issue with the relevant exercise number.
  In the body, describe the incorrect argument, and include a corrected one if you have it.
- For pull requests, rewrite the incorrect solution in the relevant `.tex` file, and I will update it to use my macros.

Thank you to those who offer their time and resources for further development of the manual.

## License, Attribution and Disclaimer

The solutions in this repository are licensed under the [Creative Commons Attribution 4.0 International License](LICENSE.txt) (CC BY 4.0).

Exercise statements are reproduced, with minor typographical changes, from Sheldon Axler, _Linear Algebra Done Right_, 4th ed. (Springer, 2024), licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/).
They are not covered by this repository's license and may not be used commercially.
Because the compiled PDF contains these statements, the PDF as a whole may not be used commercially either.

This is an independent educational project intended solely as a study aid.
It is not affiliated with, sponsored by, or endorsed by the author or the publisher.
The materials are provided "as is," without warranty of any kind regarding mathematical accuracy or completeness.

© 2026 blanketism