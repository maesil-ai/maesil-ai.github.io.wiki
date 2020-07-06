# Issues

* [How to Contribute in Issues](#how-to-contribute-in-issues)
* [Submitting a Bug Report](#submitting-a-bug-report)
* [Triaging a Bug Report](#triaging-a-bug-report)
* [Resolving a Bug Report](#resolving-a-bug-report)

## How to Contribute in Issues

프로젝트에서 문제를 발견하면, 문제 해결에 기여할 수 있는 방법은 세 가지가 있습니다.

1. 기존에 발견되지 않은 문제라면, Issue를 열어서, 문제가 있다는 것을 알립니다. 
2. Issue에서 제시된 적 있는 문제라면, Issue에서 토론해 주세요. 문제가 발생하는 테스트 케이스를 제시하거나, 문제를 해결하는 방법을 제안해서 서술해 주세요.
3. Pull request를 만듭니다. Repository의 일부를 바꾸어서, 구체적이고 검토 가능한 방식으로 문제를 해결합니다.



## 1. Submitting a Bug Report

When opening a new issue in RosettaStone issue tracker, users will be
presented with a basic template that should be filled in.

```markdown
<!--
Thank you for reporting an issue.

This issue tracker is for bugs and issues found within RosettaStone.

Please fill in as much of the template below as you're able.

Platform: output of `lsb_release -a` (Ubuntu), version (macOS) or version and 32 or 64-bit (Windows)
Compiler: output of `g++ -v` (g++), `clang --version` (clang), version of Xcode (apple-clang) or version of Microsoft Visual Studio (MSVC)

If possible, please provide code that demonstrates the problem, keeping it as
simple and free of external dependencies as you are able.
-->

* **Platform**:
* **Compiler**:

<!-- Enter your issue details below this comment. -->
```

If you believe that you have uncovered a bug in Node.js, please fill out this
form, following the template to the best of your ability. Do not worry if you
cannot answer every detail, just fill in what you can.

The two most important pieces of information we need in order to properly
evaluate the report is a description of the behavior you are seeing and a simple
test case we can use to recreate the problem on our own. If we cannot recreate
the issue, it becomes impossible for us to fix.

See [How to create a Minimal, Complete, and Verifiable example](https://stackoverflow.com/help/mcve).

## 2. Triaging a Bug Report

Once an issue has been opened, it is not uncommon for there to be discussion
around it. Some contributors may have differing opinions about the issue,
including whether the behavior being seen is a bug or a feature. This discussion
is part of the process and should be kept focused, helpful, and professional.

Short, clipped responses—that provide neither additional context nor supporting
detail—are not helpful or professional. To many, such responses are simply
annoying and unfriendly.

Contributors are encouraged to help one another make forward progress as much
as possible, empowering one another to solve issues collaboratively. If you
choose to comment on an issue that you feel either is not a problem that needs
to be fixed, or if you encounter information in an issue that you feel is
incorrect, explain *why* you feel that way with additional supporting context,
and be willing to be convinced that you may be wrong. By doing so, we can often
reach the correct outcome much faster.

## 3. Resolving a Bug Report

In the vast majority of cases, issues are resolved by opening a Pull Request.
The process for opening and reviewing a Pull Request is similar to that of
opening and triaging issues, but carries with it a necessary review and approval
workflow that ensures that the proposed changes meet the minimal quality and
functional guidelines of RosettaStone project.