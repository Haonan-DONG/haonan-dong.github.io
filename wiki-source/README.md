# Research wiki

Edit `source/projects/carla-simulation.md` for CARLA, OpenVINS and FAST-LIO2 to maintain the project notes. Add new pages to `source/index.rst`.

The site uses Sphinx, MyST Markdown and the Read the Docs theme. The configuration and starter content are maintained here; built pages are published in `../wiki/`.

From the website repository root, build with:

```powershell
python -m venv .venv-wiki
.\.venv-wiki\Scripts\python.exe -m pip install -r wiki-source/requirements.txt
.\.venv-wiki\Scripts\python.exe -m sphinx -W --keep-going -d .wiki-doctrees -b html wiki-source/source wiki
```

Commit the edited source and rebuilt `wiki/` pages together, then push to the GitHub Pages publishing branch. The public wiki URL is https://haonan-dong.github.io/wiki/.

The navigation framework is inspired by the LiDAR-Vision Fusion Wiki at https://zhengchunran.com/liv-fusion-wiki/. This starter has original notes and configuration and retains the theme attribution in the generated footer.
