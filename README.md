

### A Note on Cloning in the Future

Because this repository now relies on submodules, standard cloning won't automatically pull down the code inside the sub-repositories. To clone this workspace to a new machine, use the `--recursive` flag:

```bash
git clone --recursive <workspace-repo-url>

```

If you forget the flag and clone normally, you can always fetch the submodule contents after the fact by running:

```bash
git submodule update --init --recursive

```