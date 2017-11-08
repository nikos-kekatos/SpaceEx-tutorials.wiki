## Conversion to other formats

To transform the `mkdocs` documentation to PDF formats, you can use [mkdocs-pandoc](https://github.com/jgrassler/mkdocs-pandoc). If the required tools are installed, go to the `/Documentation` folder and run:

```bash
$ mkdocs2pandoc > SpaceEx-tutorials.pd
$ pandoc --toc -f markdown+grid_tables+table_captions -o SpaceEx-tutorials.pdf SpaceEx-tutorials.pd
```

---

See also:

- [wkhtmltopdf](https://wkhtmltopdf.org/index.html)