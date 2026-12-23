# book-inspection

An Agent Skill that reads a finished book manuscript and lists what is wrong, with the place and the quoted line. It
is made for nonfiction, activity and children's books.

It looks for broken promises between outline and text, numbers that contradict each other, repeated ideas, missing
safety notes, leftovers and copy-risk phrases. It never rewrites your book.

## Example of a finding

| Place | Check | Severity | Proof | What to do |
|---|---|---|---|---|
| Ch. 6, section 1 and 3 | Numbers | ERROR | "work 50 minutes" / "work 90 minutes" | Say which rhythm is for which kind of work |

(An invented example.)

## Install

Copy this folder to `~/.claude/skills/book-inspection` and ask: *"Is my book ready? Here is the manuscript."* The folder
follows the open Agent Skills format (`SKILL.md`), so other agents that read it can use it too. There is no script and
nothing to install.

## What it does not do

- It is instructions for an AI agent. The agent can miss faults or report wrong ones, so read each finding yourself.
- It is not a plagiarism check and it does not confirm facts.
- Your manuscript goes to the AI service that runs your agent. Check that service's privacy terms first.
- It does not check print files. For Amazon KDP paperbacks see
  [kdp-file-check](https://github.com/ibo-studio-books/kdp-file-check).

## About

Made by **IBO Studio Books**, a small publisher of printable journals and activity books:
[Payhip](https://payhip.com/ibostudio) · [Ko-fi](https://ko-fi.com/ibostudiobooks/shop)

Written with the help of AI. MIT licence. Not connected with or endorsed by Amazon.
