# College access and economic mobility

A Jupyter notebook dashboard by The Tetrarchy for DS2022. Voilà runs the notebook and shows its dashboard with working controls.

## Copy into the repository

Extract the ZIP and put the five files directly in your group's local GitHub repository folder. Keep the notebook and CSV together. Keep `requirements.txt` and `runtime.txt` at the repository root for Binder. If the repository already has dependency files, merge the dashboard's requirements into the configuration that Binder will use. Binder looks in `binder/` or `.binder/` first if those directories exist.

| File | Purpose |
| --- | --- |
| `college_mobility_dashboard.ipynb` | Source code, text, charts, and widgets |
| `college_mobility.csv` | Cleaned project data with 2,199 college or reporting-group rows |
| `requirements.txt` | Python packages for local and Binder runs |
| `runtime.txt` | Python 3.12 for Binder |
| `DASHBOARD_SETUP.md` | Local and public launch instructions |

The notebook uses the CSV in the checkout. It requires no credentials, database, or downloaded dataset at startup. [Opportunity Insights Mobility Report Cards](https://opportunityinsights.org/paper/undermatching/)

## Run locally

Open a terminal in the repository. In WSL or another Bash shell with Python 3.12:

```bash
py -3.12 -m venv .dashboard-venv
.\.dashboard-venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
voila college_mobility_dashboard.ipynb
```

If you use `uv`, these are equivalent:

```bash
uv venv .dashboard-venv --python 3.12
source .dashboard-venv/bin/activate
uv pip install -r requirements.txt
voila college_mobility_dashboard.ipynb
```

Open the local URL printed in the terminal if the browser does not open automatically. Press Ctrl+C in that terminal when you finish. In PowerShell, create the environment with `py -3.12 -m venv .dashboard-venv` and activate it with `.\.dashboard-venv\Scripts\Activate.ps1`.

For a local rehearsal, launch Voilà from this same checkout and keep its terminal open.

## Publish with Binder

1. Confirm that the GitHub repository is public. In GitHub Desktop, review the changes, commit the five files, and click **Push origin**. The command-line equivalent from the repo folder is:

   ```bash
   git add college_mobility_dashboard.ipynb college_mobility.csv requirements.txt runtime.txt DASHBOARD_SETUP.md
   git commit -m "Add college mobility dashboard"
   git push
   ```

2. Go to [mybinder.org](https://mybinder.org/). Enter your public GitHub repository URL. Leave **Git ref** blank to use the default branch, or enter the branch you pushed to. Change **Path to a notebook file** from **File** to **URL** and enter:

   ```text
   voila/render/college_mobility_dashboard.ipynb
   ```

3. Click **Launch** and wait for the first build. Open **Explore** and change one filter. Copy the reusable link shown on the Binder setup page. It has this format:

   ```text
   https://mybinder.org/v2/gh/OWNER/REPO/HEAD?urlpath=voila%2Frender%2Fcollege_mobility_dashboard.ipynb
   ```

   Replace `OWNER/REPO` with the actual GitHub owner and repository name. Replace `HEAD` with the branch name when using a different branch. A commit SHA pins the launch to the exact version you submit. You can also paste the generated Binder badge into the repository's README.

4. Test that same link in a private browser window before submitting. This checks the public launch a grader will use.

The professor is asking for the **public Binder launch link that opens the notebook in Voilà**. Use this link in the Piazza post and as the dashboard URL on Canvas. A Binder session URL containing `/user/` is tied to one running session. The reusable `mybinder.org/v2/gh/...` launch URL can start a fresh session as long as the public repository, chosen revision, notebook path, and Binder service remain available. The first build may take several minutes. MyBinder typically stops a session after about ten minutes of inactivity. [Course instructions](https://ontoligent.github.io/DS2023/dashboards/#publishing-with-binder-and-github) · [Binder usage guidelines](https://mybinder.readthedocs.io/en/latest/about/user-guidelines.html)

## Try the dashboard

- **Overview** introduces the questions and historical data. The two reference charts show all college groups.
- **Explore** contains the three median rates and four interactive charts. Sector and Tier apply across Explore. Reset restores all controls.
- **Q1** switches between the share from the bottom fifth and the top-minus-bottom share gap. Group the violins by sector or tier.
- **Q2** switches between rankings by tier and a scatterplot of access versus conditional success. Minimum cohort size narrows the Q2 comparisons. Expand the list below the tier view to see leader names and rates.
- **Q3** compares up to four college groups. Start typing a name and choose the suggestion. Expand the results table for the gap between the highest and lowest parental-income fifths.
- **Q4** switches between the direction and size of enrollment-share changes. The orange ribbons highlight college groups whose bottom-20% share fell while their bottom-40% share rose. **Opposite changes only** restricts the chart to those groups. The list below the chart gives their exact changes.
