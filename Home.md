## Quality assurance checklist

### Modular code

- [3] Individual pieces of logic are written as functions. Classes are used if more appropriate.
- [2] Code is grouped in themed files (modules) and is packaged for easier use.
- [3] Main analysis scripts import and run high level functions from the package.
- [3] Low level functions and classes carry out one specific task. As such, there is only one reason to change each function.
- [2] Repetition in the code is minimalised. For example, by moving reusable code into functions or classes.

### Good coding practices

- [2] Names used in the code are informative and concise.
- [2] Names used in the code are explicit, rather than implicit. (Lan's comment: too explicit someimes. I hate lengthy names)
- [2] Code logic is clear and avoids unnecessary complexity.
- [3] Code follows a standard style, e.g. [PEP8 for Python](https://www.python.org/dev/peps/pep-0008/) and [Google](https://google.github.io/styleguide/Rguide.html) or [tidyverse](https://style.tidyverse.org/) for R.

### Project structure

- [5] A clear, standard directory structure is used to separate input data, outputs, code and documentation.
- [4] Packages follow a standard structure.

### Code documentation

- [3] Comments are used to describe why code is written in a particular way, rather than describing what the code is doing.
- [3] Comments are kept up to date, so they do not confuse the reader.
- [3] Code is not commented out to adjust which lines of code run.
- [2] All functions and classes are documented to describe what they do, what inputs they take and what they return.
- [3] Python code is [documented using docstrings](https://www.python.org/dev/peps/pep-0257/). R code is [documented using `roxygen2` comments](https://cran.r-project.org/web/packages/roxygen2/vignettes/roxygen2.html).
- [2] Human-readable (preferably HTML) documentation is generated automatically from code documentation.

### Project documentation

- [3] A README file details the purpose of the project, basic installation instructions, and examples of usage.
- [2] Where appropriate, guidance for prospective contributors is available including a code of conduct.
- [2] If the code's users are not familiar with the code, desk instructions are provided to guide lead users through example use cases.
- [2] The extent of analytical quality assurance conducted on the project is clearly documented.
- [2] Assumptions in the analysis and their quality are documented next to the code that implements them. These are also made available to users.
- [3] Copyright and licenses are specified for both documentation and code.
- [3] Instructions for how to cite the project are given.
- [3] Releases of the project used for reports, publications, or other outputs are versioned using a standard pattern such as [semantic versioning](https://semver.org/).
- [2] A summary of [changes to functionality are documented in a changelog](https://keepachangelog.com/en/1.0.0/) following releases. The changelog is available to users.
- [2] Example usage of packages and underlying functionality is documented for developers and users.

### Version control

- [4] Code is [version controlled using Git](https://git-scm.com/).
- [4] Code is committed regularly, preferably when a discrete unit of work has been completed.
- [4] An appropriate branching strategy is defined and used throughout development.
- [5] Code is open-sourced. Any sensitive data are omitted or replaced with dummy data.
- [4] Committing standards are followed such as appropriate commit summary and message supplied.
- [4] Commits are tagged at significant stages. This is used to indicate the state of code for specific releases or model versions.
- [3] Continuous integration is applied through tools such as [GitHub Actions](https://github.com/features/actions), to ensure that each change is integrated into the workflow smoothly.

### Configuration

- [3] Credentials and other secrets are not written in code but are configured as environment variables.
- [3] Configuration is written as code, and is clearly separated from code used for analysis.
- [2] The configuration used to generate particular outputs, releases and publications is recorded.
- [3] If appropriate, multiple configuration files are used and interchangeable depending on system/local/user.

### Data management

- [5] All data for analysis are stored in an open format, so that specific software is not required to access them.
- [5] Input data are stored safely and are treated as read-only.
- [5] Input data are versioned. All changes to the data result in new versions being created, or [changes are recorded as new records](https://en.wikipedia.org/wiki/Slowly_changing_dimension).
- [5] All input data is documented in a data register, including where they come from and their importance to the analysis.
- [5] Outputs from your analysis are disposable and are regularly deleted and regenerated while analysis develops. Your analysis code is able to reproduce them at any time.
- [2] Non-sensitive data are made available to users. If data are sensitive, dummy data is made available so that the code can be run by others.
- [4] Data quality is monitored, as per [the government data quality framework](https://www.gov.uk/government/publications/the-government-data-quality-framework/the-government-data-quality-framework).
- [2] Fields within input and output datasets are documented in a data dictionary.
- [5] Large or complex data are stored in a database.

### Peer review

- [3] Peer review is conducted and recorded near to the code. Merge or pull requests are used to document review, when relevant.
- [3] Pair programming is used to review code and share knowledge.
- [3] Users are encouraged to participate in peer review.

### Testing

- [ ] Core functionality is unit tested as code. See [`pytest` for Python](https://docs.pytest.org/en/stable/) and [`testthat` for R](https://testthat.r-lib.org/). 
- [ ] Code based tests are run regularly.
- [ ] Bug fixes include implementing new unit tests to ensure that the same bug does not reoccur.
- [ ] Informal tests are recorded near to the code.
- [ ] Stakeholder or user acceptance sign-offs are recorded near to the code.
- [ ] Test are automatically run and recorded using continuous integration or git hooks.
- [ ] The whole process is tested from start to finish using one or more realistic end-to-end tests.
- [ ] Test code is clean an readable. Tests make use of fixtures and parametrisation to reduce repetition.

### Dependency management

- [2] Required passwords, secrets and tokens are documented, but are stored outside of version control.
- [3] Required libraries and packages are documented, including their versions.
- [3] Working operating system environments are documented.
- [4] Example configuration files are provided.
- [3] Where appropriate, code runs independent of operating system (e.g. suitable management of file paths).
- [2] Dependencies are managed separately for users, developers, and testers.
- [4] There are as few dependencies as possible.
- [5] Package dependencies are managed using an environment manager such as [virtualenv for Python](https://virtualenv.pypa.io/en/latest/) or [renv for R](https://rstudio.github.io/renv/articles/renv.html).

### Logging

- [1] Misuse or failure in the code produces informative error messages.
- [1] Code configuration is recorded when the code is run.
- [1] Pipeline route is recorded if decisions are made in code.

### Project management

- [4] The roles and responsibilities of team members are clearly defined.
- [5] An issue tracker (e.g GitHub Project, Trello or Jira) is used to record development tasks.
- [5] New issues or tasks are guided by users’ needs and stories.
- [5] Issues templates are used to ensure proper logging of the title, description, labels and comments.
- [3] Acceptance criteria are noted for issues and tasks. Fulfilment of acceptance criteria is recorded.
- [4] Quality assurance standards and processes for the project are defined. These are based around [the quality assurance of code for analysis and research guidance document](https://best-practice-and-impact.github.io/qa-of-code-guidance/intro.html).
