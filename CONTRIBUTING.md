# Contributing

Bug reports, ideas and pull requests are welcome.

## Report a bug

Open an [issue](https://github.com/huseyincancalti/Borasuki/issues/new) and include:

- Borasuki version (shown in the update section of Settings)
- Windows version, GPU and driver version
- The steps that lead to the problem, and the video's resolution, frame rate and format
- A screenshot, and the package from **Save diagnostics package** (read it before attaching it)

## Suggest a feature

Open an [issue](https://github.com/huseyincancalti/Borasuki/issues/new) that says what you want to do and why.

## Send a pull request

With Python 3.13 on Windows:

```powershell
py -3.13 -m pip install -e .
py -3.13 main.py
```

Running a job also needs the in-app processing setup and a compatible NVIDIA GPU.

Run the tests before opening the pull request. One packaging test expects Borasuki itself not to be installed, so remove the editable install first (the dependencies stay):

```powershell
py -3.13 -m pip uninstall -y borasuki
py -3.13 -m unittest discover -s tests -p "test_*.py"
node tests/file_drop_frontend.cjs
node tests/preparation_frontend.cjs
```

Branch from `main` (for example `fix/queue-retry`). In the pull request, say what changed, why, and how you checked it. Release builds are covered in [docs/RELEASE_VALIDATION.md](docs/RELEASE_VALIDATION.md).

## Translations

Interface text is in `borasuki/locales/en.json` and `tr.json`. Keep the keys and `{placeholders}` the same in both.

## Contact

karakedidub@gmail.com
