# Writing Context

Writing Context is a reusable AI skill that provides personalized writing context through authentic writing samples, optional writing preferences, and linguistic reference material. Use it alongside a writing prompt to draft or revise content in your own writing style.

The skill selects relevant samples, observes how you write, and applies those observations to the requested task. No programming or prior GitHub experience is required.

## Getting Started

### 1. Download the repository

1. Open this repository's main page on GitHub.
2. Click the green **Code** button above the file list.
3. Select **Download ZIP**.
4. Open your Downloads folder and extract the ZIP (on Windows, right-click and select **Extract All**; on macOS, double-click it).
5. Rename the extracted folder from `writing-context-main` to `writing-context`.

You do not need a GitHub account, Git, or a code editor to use your downloaded copy. See [GitHub's download instructions](https://docs.github.com/en/repositories/working-with-files/using-files/downloading-source-code-archives) if needed.

### 2. Add your writing samples

Open the `writing-context` folder on your computer and locate `samples/`. It contains suggested categories for academic, professional, personal, and general writing.

Choose examples you wrote yourself without AI assistance. Prefer samples that reflect your normal writing style. Remove sensitive information, other people's correspondence, and material you are not authorized to share.

To add a sample:

1. Open a plain-text editor such as Notepad on Windows or TextEdit on macOS (select **Format > Make Plain Text** in TextEdit).
2. Copy and paste your original writing into a new document. Preserve paragraph breaks and relevant formatting using Markdown where possible.
3. Save the document with a descriptive name ending in `.md`, such as `client-update.md`. On Windows, select **All files** in the Save as type menu if necessary; check that the name does not end in `.md.txt`.
4. Save or move the file into the appropriate folder under `samples/`, such as `samples/professional/emails/`.
5. Repeat for any other samples you wish to include.

Markdown files are plain-text files with a `.md` extension. You can learn the basics in [GitHub's Markdown guide](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax).

Example:

```text
samples/
├── academic/
│   └── research-papers/
│       └── research-paper.md
├── professional/
│   └── emails/
│       ├── client-introduction.md
│       └── project-update.md
└── personal/
    └── narratives/
        └── personal-narrative.md
```

You do not need to fill every folder. Empty folders are ignored, and there is no minimum number of samples. Multiple representative examples are helpful when available.

You may create new folders or subfolders, rename existing ones, and remove categories you do not need. For example, you can create `samples/professional/technical-documentation/` using your computer's file manager. The skill is designed to discover new categories without edits to `SKILL.md`.

If you have only personal narratives but request a professional email, the skill should still use those narratives to learn transferable aspects of your style while respecting the email format.

### 3. Define writing preferences (optional)

Make a copy of `preferences.example.md` in the main folder and name it `preferences.md`. Open it in a text editor and add any explicit preferences you want the AI to follow. You can leave any section blank or add your own sections.

You do not need to complete this file to use the skill.

### 4. Prepare the skill for installation

Keep `SKILL.md`, `references/`, `samples/`, and your optional `preferences.md` together in the `writing-context` folder. Review the files before uploading; do not include material you are unwilling or unauthorized to send to your AI provider.

For platforms that accept a ZIP containing the skill folder, compress the customized `writing-context` folder using your computer's file manager (Windows: right-click and choose the ZIP/compress option; macOS: right-click and choose **Compress**). Check that the archive includes your added samples and the reference file, not just `SKILL.md`.

## Installation

Platform features and upload permissions vary by account and may change. The instructions below are based on the providers' documentation; this repository's behavior has not yet been independently verified on every platform.

### ChatGPT

1. Sign in at [chatgpt.com](https://chatgpt.com/).
2. Open **Plugins** in the sidebar and select **Skills**.
3. Choose **Add > Upload from your computer** and upload your customized skill package in the format requested by the interface.
4. Confirm that the skill is installed and available, and that its supporting files are included.
5. Start a chat and ask ChatGPT to use `writing-context` alongside your writing request.

Native Skills availability depends on your plan and workspace settings. If the Skills or upload option is unavailable, attach `SKILL.md`, the reference, relevant writing samples, and optional preferences to a chat instead. Tell ChatGPT to follow the skill instructions and identify the categories of your attached samples. This is a manual alternative, not a native skill installation.

Official guide: [Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt).

### Claude

1. Sign in at [claude.ai](https://claude.ai/).
2. Open **Customize > Skills**.
3. Select **+**, then **Create skill > Upload a skill**.
4. Upload the ZIP containing your customized `writing-context` folder.
5. Enable the skill and request it by name in a new chat.

If skills are unavailable, check code execution and any organization restrictions.

Official guides: [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) and [Create custom skills](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills).

### Gemini

1. Sign in at [gemini.google.com](https://gemini.google.com/).
2. Open **Customize > Skills**.
3. Select **Create > Upload**.
4. Select your customized `writing-context` folder directly so that `SKILL.md` is at its root. If using a ZIP instead, follow Gemini's requirements for the archive layout.
5. Review and save the skill, confirming that the sample and reference files are included.
6. In a chat, select the skill using `/` or `@`, depending on the interface, or request it by name.

If your account still uses Gems, consult Google's transition guide. A manually configured Gem may not preserve the skill's folder structure.

Official guides: [Create and manage skills in Gemini](https://support.google.com/gemini/answer/17094296) and [Transition from Gems to skills](https://support.google.com/gemini/answer/18560919).

## Usage

Use Writing Context alongside a prompt specifying what you want to write. Include the relevant facts, audience, format, length, and any other requirements.

Examples:

- Use writing-context to draft an email introducing me to a prospective client. Keep it under 150 words and use the following project details: ...
- Use writing-context to revise the paragraph below while preserving its meaning and citations: ...
- Use writing-context to help draft an introduction using the following outline and sources: ...

Review the output before using it. If the AI cannot access the supporting files, attach them directly or reinstall the complete skill.

## Updating Your Writing Samples

Keep your customized local folder as your primary copy. Add, edit, or remove samples and preferences whenever you want. Repackage and update or replace the installed skill using your platform's instructions; changes on your computer do not automatically update an uploaded skill.

To update the underlying framework, download the latest repository version and copy your existing samples and preferences into it before reinstalling. Keep a backup of your customized folder.

## Repository Structure

| File or directory | Purpose |
| --- | --- |
| `SKILL.md` | Instructions for selecting samples and applying writing context |
| `samples/` | Your categorized writing examples |
| `references/signs-of-ai-writing.md` | Supporting linguistic reference |
| `references/ATTRIBUTION.md` | Reference source and licensing information |
| `preferences.example.md` | Optional preferences template |

## Privacy

Keep your personalized copy local or in a private repository. Do not upload your samples to this public repository. The provided `.gitignore` excludes personal samples and preferences from ordinary Git tracking, but it is not a privacy guarantee and does not protect files already tracked or manually uploaded to GitHub.

If you choose to use your own private GitHub repository, see [creating a repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-new-repository) and [adding files](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository). Verify its visibility before uploading anything.

Files uploaded to AI platforms may be processed or retained according to their policies and your settings. Do not share confidential or unauthorized material.

## Limitations

Results depend on the quality and availability of your samples, the model's capabilities, and its ability to access the supporting files. The skill cannot guarantee exact style reproduction. The reference describes possible writing patterns, not definitive indicators of authorship. Review all output for accuracy and comply with applicable academic and professional AI-use requirements.

## License

The original framework is licensed under the [MIT License](LICENSE). The adapted Wikipedia reference is licensed under CC BY-SA 4.0. See [reference attribution](references/ATTRIBUTION.md) for details.
