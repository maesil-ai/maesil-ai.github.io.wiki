# Pull Requests

## 목차

* [로컬 환경 설정하기](#로컬-환경-설정하기)
  * [Step 1: Fork](#step-1-fork)
  * [Step 2: Build](#step-2-build)
  * [Step 3: Branch](#step-3-branch)
* [편집한 코드 올리기](#편집한-코드-올리기)
  * [Step 4: Code](#step-4-code)
  * [Step 5: Commit](#step-5-commit)
    * [Commit message guidelines](#commit-message-guidelines)
  * [Step 6: Rebase](#step-6-rebase)
  * [Step 7: Test](#step-7-test)
  * [Step 8: Push](#step-8-push)
  * [Step 9: Opening the Pull Request](#step-9-opening-the-pull-request)
  * [Step 10: Discuss and Update](#step-10-discuss-and-update)
    * [Approval and Request Changes Workflow](#approval-and-request-changes-workflow)
  * [Step 11: Landing](#step-11-landing)
  * [Continuous Integration Testing](#continuous-integration-testing)
  * [Code Coverage Testing](#code-coverage-testing) 
  * [Code Quality Checking](#code-quality-checking)

## 로컬 환경 설정하기

### Step 1: Fork

[GitLab](https://git.swmgit.org/swmaestro/codeblue.git)에서 프로젝트를 포크하고, 클론해서 로컬에 저장합니다.

```
$ git clone https://git.swmgit.org/swmaestro/codeblue.git
$ cd codeblue
$ git remote add upstream https://git.swmgit.org/swmaestro/codeblue.git
$ git fetch upstream
```

**주의! 13.125.91.162가 아닌 git.swmgit.org로 입력하여야 합니다! IP주소로 입력하면 SSL 인증 오류가 발생합니다.**

### Step 2: Build

프로젝트에 필요한 dependency들을 로컬 환경에서 빌드하는 과정입니다.

현재는 Step 2를 거칠 필요가 없습니다.

### Step 3: Branch

로컬 환경에서 branch를 만들어줍니다. Branch는 `master` branch 바로 아래에 만들어 줍니다.

```
$ git checkout -b my-branch -t upstream/master
```

## 편집한 코드 올리기

### Step 4: Code

프로젝트 안의 소스 코드에서, 원하는 부분을 편집합니다.

편집하고 난 뒤, 코딩 스타일을 유지하고 가독성을 높게 유지해 주세요. 특히, 편집한 javascript 파일에 대해서 `eslint`와 `prettier`를 적용해 주세요.

```
$ npx eslint changed-file.js --fix
$ npx prettier changed-file.js --write
```

### Step 5: Commit

편집한 코드들을 commit합니다. 여러 개의 코드를 편집했을 경우에는, 같은 기능/부분의 편집들을 묶어서 여러 개의 commit으로 나누어주세요. 한 push request 안에 몇 개의 commit이 들어가든 괜찮습니다.

```
$ git add my/changed/files
$ git commit
```

여러 개의 commit이 합쳐질 수도 있습니다.

#### Commit 메시지 가이드라인


무엇이 왜 바뀌었는지를 서술합니다. [semantic commit messages](https://conventionalcommits.org/)의 규칙을 따릅니다.

Pull request가 merge될 때, commit 메시지들은 올바른 semantic prefix를 가지고 있어야 합니다. 다음은 올바른 semantic prefix를 가진 commit 메시지의 예시입니다.

- `feat: allow provided config object to extend other configs`
- `docs: correct spelling of CHANGELOG`
- `feat(lang): add polish language`
- `fix: correct minor typos in code`

다음은 공통된 prefix들 중 일부입니다:

  - fix: A bug fix
  - feat: A new feature
  - docs: Documentation changes
  - test: Adding missing tests or correcting existing tests
  - build: Changes that affect the build system
  - ci: Changes to our CI configuration files and scripts
  - perf: A code change that improves performance
  - refactor: A code change that neither fixes a bug nor adds a feature
  - style: Changes that do not affect the meaning of the code (linting)

Other things to keep in mind when writing a commit message:

1. The first line should:
   - contain a short description of the change (preferably 50 characters or less,
     and no more than 72 characters)
   - be entirely in lowercase with the exception of proper nouns, acronyms, and
   the words that refer to code, like function/variable names
2. Keep the second line blank.
3. Wrap all other lines at 72 columns.

#### Breaking Changes

A commit that has the text `BREAKING CHANGE:` at the beginning of its optional
body or footer section introduces a breaking API change (correlating with Major
in semantic versioning). A breaking change can be part of commits of any type.
e.g., a `fix:` & `feat:` types would all be valid, in addition to any
other type.

See [conventionalcommits.org](https://conventionalcommits.org) for more details.

### Step 6: Rebase

Once you have committed your changes, it is a good idea to use `git rebase`
(not `git merge`) to synchronize your work with the main repository.

```
$ git fetch upstream
$ git rebase upstream/master
```

This ensures that your working branch has the latest changes from `utilForever/RosettaStone`
master.

### Step 7: Test

Bug fixes and features should always come with tests. A
testing guide([How to add card](./HowToAddCard.md#step-3-add-test-code)) has been
provided to make the process easier. Looking at other tests to see how they
should be structured can also help.

Before submitting your changes in a pull request, always run the full
test suite. To run the tests:

```
bin/UnitTests
```

Make sure the linter does not report any issues and that all tests pass.
Please do not submit patches that fail either check.

### Step 8: Push

위의 테스트와 linter를 통과했다면, commit할 준비가 되었습니다.
branch를 origin에 push해서 pull request를 열 준비를 하세요.

```
$ git push origin my-branch
```

### Step 9: Opening the Pull Request

From within GitHub, opening a new pull request will present you with a template
that should be filled out:

```markdown
<!--
Thank you for your pull request. Please provide a description above and review
the requirements below.

Bug fixes and new features should include tests and possibly benchmarks.

Contributors guide: https://github.com/utilForever/RosettaStone/blob/master/Documents/Contributing.md
-->
```

### Step 10: Discuss and update

You will probably get feedback or requests for changes to your pull request.
This is a big part of the submission process so don't be discouraged! Some
contributors may sign off on the pull request right away. Others may have
detailed comments or feedback. This is a necessary part of the process
in order to evaluate whether the changes are correct and necessary.

To make changes to an existing pull request, make the changes to your local
branch, add a new commit with those changes, and push those to your fork.
GitHub will automatically update the pull request.

```
$ git add my/changed/files
$ git commit
$ git push origin my-branch
```

There are a number of more advanced mechanisms for managing commits using
`git rebase` that can be used, but are beyond the scope of this guide.

Feel free to post a comment in the pull request to ping reviewers if you are
awaiting an answer on something. If you encounter words or acronyms that
seem unfamiliar, refer to this
[glossary](https://sites.google.com/a/chromium.org/dev/glossary).

#### Approval and Request Changes Workflow

All pull requests require approval from collaborators([utilForever](https://github.com/utilForever), [revsic](https://github.com/revsic), [FuZer](https://github.com/FuZer)) of the area you
modified in order to land. Whenever a maintainer reviews a pull request they
may request changes. These may be small, such as fixing a typo, or may involve
substantive changes. Such requests are intended to be helpful, but at times
may come across as abrupt or unhelpful, especially if they do not include
concrete suggestions on *how* to change them.

Try not to be discouraged. If you feel that a review is unfair, say so or seek
the input of another project contributor. Often such comments are the result of
a reviewer having taken insufficient time to review and are not ill-intended.
Such difficulties can often be resolved with a bit of patience. That said,
reviewers should be expected to provide helpful feeback.

### Step 11: Landing

In order to land, a pull request needs to be reviewed and approved by
all RosettaStone collaborators and pass CI. After that, if there are no
objections from other contributors, the pull request can be merged.

Congratulations and thanks for your contribution!

### Continuous Integration Testing

Every pull request is tested on the Continuous Integration (CI) system to
confirm that it works on RosettaStone's supported platforms.

Ideally, the pull request will pass ("be green") on all of CI's platforms.
This means that all tests pass and there are no linting errors. However,
it is not uncommon for the CI infrastructure itself to fail on specific
platforms or for so-called "flaky" tests to fail ("be red"). Each CI
failure must be manually inspected to determine the cause.

CI starts automatically when you open a pull request, everyone can restart a CI run. If you believe CI is giving a false negative, restart the tests.

### Code Coverage Testing

After CI passes, code coverage is calculated using [codecov](https://codecov.io/).

**NOTE: Passing this test isn’t essential but it is highly advised.**

Code coverage is a measurement used to express which lines of code were executed by a test suite. We use three primary terms to describe each lines executed.

- **hit** indicates that the source code was executed by the test suite.
- **partial** indicates that the source code was not fully executed by the test suite; there are remaining branches that were not executed.
- **miss** indicates that the source code was not executed by the test suite.
Coverage is the ratio of hits / (sum of hit + partial + miss). A code base that has 5 lines executed by tests out of 12 total lines will receive a coverage ratio of 41% (rounding down).

Phrased simply, code coverage provides a visual measurement of what source code is being executed by a test suite. This information indicates to the software developer where they should write new tests in the effort to achieve higher coverage.

Testing source code helps to prevent bugs and syntax errors by executing each line with a known variable and cross-checking it with an expected output.

### Code Quality Checking

After CI passes, code quality is checked using [Codacy](https://www.codacy.com/) and [LGTM](https://lgtm.com/).

**NOTE: Passing this check isn’t essential but it is highly advised.**

Software is critical in all aspects of our lives. From entertainment, shopping and dating, to business-critical systems and software where human lives are at stake. And yet preventable bugs are all too frequent.

Code quality is a loose approximation of how long-term useful and long-term **maintainable** the code is. Code that is thrown away tomorrow: Low quality. Code that is being carried over from product to product, developed further, maybe even open sourced after establishing its value: **High quality**.