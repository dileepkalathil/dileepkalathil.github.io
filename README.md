# Dileep Kalathil’s academic website

Edit the Markdown under `docs/` to update the site.

| Content | Markdown file |
| --- | --- |
| Homepage biography and profile links | [`docs/index.md`](docs/index.md) |
| Research summary | [`docs/_includes/home/research.md`](docs/_includes/home/research.md) |
| Selected publications | [`docs/_includes/home/selected-publications.md`](docs/_includes/home/selected-publications.md) |
| Full publications list | [`docs/publications.md`](docs/publications.md) |
| Group | [`docs/group.md`](docs/group.md) |
| Teaching | [`docs/teaching.md`](docs/teaching.md) |
| Videos | [`docs/videos.md`](docs/videos.md) |

For inline review notes, wrap the text in `{% comment %}` and `{% endcomment %}`. Jekyll omits the note from the page. Remove private notes before committing to a public repository, or keep them in the local `Content/` folder.

## Local preview

With Jekyll and WEBrick installed on your Ruby, run this from the repository root.

```sh
jekyll serve --source docs --destination _site --host 127.0.0.1 --port 8765
```

Open [the local preview](http://127.0.0.1:8765/) and refresh after edits. GitHub Pages can build the same Markdown from `main` and `/docs`.
