# Flags to Futures | NCyTE Sandbox to Syllabus

**Friday, December 4, 2026 · 11:00 a.m.–12:00 p.m. Pacific · Virtual**

An independent NCyTE Sandbox to Syllabus version of the Flags to Futures CTFd faculty workshop. The familiar flag → books → diploma identity is combined with NCyTE and Sandbox to Syllabus logos.

**Proposed GitHub repository:** `https://github.com/kristinechristensen/sandbox-to-syllabus` (not created automatically)  
**GitHub Pages after publication:** `https://kristinechristensen.github.io/sandbox-to-syllabus/`  
**Live workshop website:** `index.html`  
**Deployment options:** `deployment-options.html`  
**Create challenges:** `create-challenges.html`  

## Webinar learning outcomes

1. Explain how CTF activities support active learning and student engagement.
2. Describe how to deploy and configure CTFd using Docker.
3. Create, customize, and import CTF challenges with flags, hints, and scoring.
4. Apply strategies for integrating CTFd into classroom instruction and formative assessment.

The one-hour agenda and outcomes appear on the homepage. The original 25 examples and their supporting evidence and instructor solutions are preserved. Instructions for Podman, Windows, and live-server deployment are supplementary, not additional required live demos.

## New repository setup

1. On GitHub, select **New repository** and name it `sandbox-to-syllabus`. Choose public if you want free public GitHub Pages hosting, and remember this collection contains instructor flags and answers.
2. Upload **the extracted contents of this package**, not just the ZIP. Keep the root `index.html`, `site.css`, `site.js`, and the complete `assets/`, `challenges/`, `ctfd/`, and `resources/` folders.
3. Under **Settings → Pages**, select **Deploy from a branch**, branch **main**, directory **/(root)** and save.
4. Test the live site at `https://kristinechristensen.github.io/sandbox-to-syllabus/` after GitHub reports it is published. Verify challenge filtering, evidence downloads, copy buttons, and the slide link.

**Important:** This is a different repository from `kristinechristensen/ctf`. The original is unchanged. Do not publish tokens, passwords, or `.ctf/config`. Students should not receive instructor solutions in graded contests.

# Faculty CTFd Challenge Library: 25 Challenges

A GitHub-ready, editable collection of **25 classroom CTFd challenges**: 7 general IT, 7 networking, 5 cybersecurity, 6 computer science (3 Python and 3 Rust). Each challenge includes a `challenge.yml` specification, student evidence/starter file under `dist/`, a zero-cost hint, and an instructor solution under `writeup/SOLUTION.md`.

**Status:** YAML and artifact consistency validated locally. The package has **not** been imported into a running CTFd instance in this environment. Verify with your installed ctfcli/CTFd versions on a clean test instance before using it in class.

## Quick overview

| Area | Challenges | Points |
| --- | ---: | ---: |
| General IT | 7 | 335 |
| Networking | 7 | 395 |
| Computer Science / Python | 3 | 210 |
| Computer Science / Rust | 3 | 285 |
| Cybersecurity | 5 | 390 |
| **Total** | **25** | **1615** |

See `CHALLENGE_INDEX.csv` for the full inventory.

## Publish to GitHub

1. Unzip the project.
2. Create a new repository named `sandbox-to-syllabus` in the `kristinechristensen` account.
3. In a terminal inside this project folder:

```bash
git clone https://github.com/kristinechristensen/sandbox-to-syllabus.git
cd sandbox-to-syllabus
# Copy the new site and challenge files into this clone
git add .
git commit -m "Add Flags to Futures website and challenges"
git push origin main
```

Do not commit a `.ctf/config` containing your real CTFd API token; `.ctf/` is excluded by `.gitignore`. **This educational package deliberately includes answer flags and instructor solutions. Make the repository private if students should not see them.** A public GitHub repository is not suitable for keeping assessment answers secret. Consider using a private instructor repository and distributing only the `dist/` artifacts to students through CTFd.

## Import using ctfcli (recommended on a TEST CTFd instance)

Install and initialize `ctfcli` in this project directory:

```bash
pipx install 'ctfcli==0.1.8'
cd sandbox-to-syllabus
ctf init
```

Supply your CTFd URL, such as `http://localhost:8000`, and an administrator API token. This stores credentials in `.ctf/config` locally. Do not upload it.

Then register each local challenge folder. From the project root:

```bash
for dir in challenges/*; do
  ctf challenge add "$dir"
done
```

After registering the challenge folders, run:

```bash
ctf challenge install
```

If your installed ctfcli expects individual paths, use the single-challenge approach below to confirm the CLI first:

```bash
ctf challenge add challenges/01-it-ticket-triage
ctf challenge install challenges/01-it-ticket-triage
```

**Important:** `ctf challenge install` creates new challenges. If the destination already contains a challenge with the same name, prefer testing against a new CTFd instance and review sync behavior before updating anything. No challenge in this collection requires a live vulnerable server.

### Alternative: manual upload

For any one challenge, use `challenge.yml` to copy the description, flags, and hint into the CTFd admin interface; upload the referenced file from `dist/`; paste the instructor `writeup/SOLUTION.md` into the Solution tab and select **Visible after Solve**. This works without ctfcli.

## Editing and reuse

- Change the scenario, points, flags, and file references in each `challenge.yml`.
- Edit or replace evidence under `dist/` and update the corresponding writeup.
- Use `ctf challenge sync` only after verifying the target is the correct existing challenge.
- Keep an instructor master in GitHub and import selected activities into a new CTFd instance each semester.
- The names and flags in this repository are intentionally predictable for training and demonstrations. Replace flags before graded student use, particularly if the repository is public.
- Rust examples can be compiled using `rustc filename.rs` and run as local command-line programs; Python examples use Python 3.

## Challenge structure

```text
challenges/18-cs-rust-ownership/
  challenge.yml
  README.md
  dist/ownership.rs
  writeup/SOLUTION.md
```

## Compatibility and safety

- Challenge YAML follows the official ctfcli challenge specification v0.1, including `solution.path` and `state: solved` as supported by newer ctfcli releases.
- This set uses **standard static-flag challenges** and local evidence files only. It does not run remote container services or execute untrusted student code on the CTFd server.
- The log entries, tickets, and IPs are educational examples, not evidence from a real person or institution.
- Test challenge availability, file downloads, flags, and solution visibility using a separate participant account before deploying to a class.
- In an isolated NETLAB+ environment, ensure GitHub access only during import, or import from the local extracted project.

Official references: https://github.com/CTFd/ctfcli and https://docs.ctfd.io/docs/management/ctfcli/challenges/


## Flags to Futures CTF workshop website

This repository also includes a static GitHub Pages website at `index.html`, with copy-and-paste VM commands, the 25-challenge browser, and instructor-friendly downloads. See `GITHUB_PAGES_GUIDE.md` for publication steps. Instructor solutions are intentionally included for this training collection.

## Create-your-own challenge tutorial

Open [Create Challenges](create-challenges.html) for manual creation steps and five complete copy-ready examples. The tutorial includes descriptions, flags, hints, solutions, and instructions for testing in a Firefox Private Window.

## Create-your-own challenge tutorial

Open [Create Challenges](create-challenges.html) for manual creation steps and five complete copy-ready examples. The tutorial includes descriptions, flags, hints, solutions, and instructions for testing in a Firefox Private Window.


## Modern Flags to Futures visuals

The website and CTFd homepage use the progression **Flags → Books → Diploma** to represent engagement, learning, and future opportunities. Brand artwork is in `assets/flags-books-diploma-logo.png`; a compact icon is in `assets/favicon.svg`. The reusable AI challenge-generation prompt is available in `resources/`.


## Logo and homepage pathway refinements

The hero logo uses `assets/flags-books-diploma-symbols.png` for the original flag, books and diploma illustration, and **live HTML text** for a crisp, scalable “Flags to Futures” wordmark. This removes the pixelated outline around the previous raster lettering. `site.css` styles the wordmark and displays the Challenges → Learning → Futures progression in a single row on desktop, wrapping to a vertical stack on small screens. The original logo PNG remains in `assets/` as an archival asset.


## Navigation and numbering

The homepage sections are numbered 01 through 08, without duplicates. The complete manual challenge-building walkthrough lives only at [`create-challenges.html`](create-challenges.html), linked from the navigation.


## Reusable challenge-generation prompt

Open [AI challenge-building prompt](ai-challenge-prompt.html) to copy a faculty-ready prompt for creating CTFd challenges. A Markdown copy is in `resources/AI_PROMPT_CREATE_CTFD_CHALLENGE.md`. Review all generated content, test each flag, and keep instructor solutions separate from public learner files.
