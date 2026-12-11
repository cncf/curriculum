# Contributing

Thanks for helping keep the CNCF exam curricula up to date.

## What is in this repository

Each exam has a folder with a README.md that summarises its curriculum (domains, weightings, competencies and useful links), and its current curriculum PDF at the root, named <EXAM>_Curriculum.pdf. Previous PDFs are kept in old-versions/.

## Updating an exam curriculum

1. Add the new PDF at the root as <EXAM>_Curriculum.pdf, replacing the current file.
2. Move the previous PDF to old-versions/:
   - <EXAM>_Curriculum_v<version>.pdf when the PDF has a version (for example CKA_Curriculum_v1.37.pdf);
   - <EXAM>_Curriculum_<YYYY-MM-DD>.pdf when it does not, using the date it was first added to this repository.
3. Update the exam README.md from the new PDF: the domain table and weightings, the competencies, and any links that changed.
4. Update the exam list in the root README.md if the version is shown there.
5. Open a pull request describing what changed between the two versions.

Keep one exam per pull request when possible, so the diff is easy to review.

## Adding a new exam

Create <exam>/README.md in the same layout as the other exams, add the PDF at the root as <EXAM>_Curriculum.pdf, and add the exam to the root README.md.

## Naming convention

- Upper-case exam code, then _Curriculum: CKA_Curriculum.pdf
- Lower-case v for versions: v1.37, v1.12.0
- No spaces in file names

## Commits

- Use short, imperative messages, for example:

    docs: correct the CKS domain weightings

- Every commit must be signed off for the DCO check. git commit -s adds:

    Signed-off-by: Your Name <your@email>

  The name and email must match the commit author.

## Pull requests

- Explain what changed and why, and link the related issue.
- The DCO check must pass before merging.
