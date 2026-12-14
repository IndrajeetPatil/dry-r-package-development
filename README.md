# DRY R Package Development

[![Build and Deploy Presentation](https://github.com/IndrajeetPatil/dry-r-package-development/actions/workflows/build-presentation-r.yaml/badge.svg)](https://github.com/IndrajeetPatil/dry-r-package-development/actions/workflows/build-presentation-r.yaml)

This presentation contains tips on how to develop R packages without
violating the DRY (Don't Repeat Yourself) Principle in

- documentation
- unit testing
- vignette setup
- data
- conditions

Link to slides:
<https://www.indrapatil.com/dry-r-package-development/>

<img src="media/simpsons.webp" width="50%" alt="Simpsons cartoon where a character is writing on the blackboard that they will not repeat themselves while repeating themselves by writing the same thing again and again" />

## Running locally

Install [R](https://cloud.r-project.org/), [Quarto](https://quarto.org/), and [just](https://github.com/casey/just) (`brew install just` on macOS), then install the dependencies and preview the slides locally:

```bash
just install
just preview
```

## Acknowledgements

The visual design uses a Solarized Light palette (see [DESIGN.md](DESIGN.md)). Third-party illustrations and memes remain the property of their respective copyright holders and are used for commentary and illustration.

## Licence

Repository-authored material is released under the [CC0 1.0 Universal](LICENSE) licence. Third-party images keep their own licences and terms.

## Feedback

Feedback and suggestions are welcome in [the issue tracker](https://github.com/IndrajeetPatil/dry-r-package-development/issues).
