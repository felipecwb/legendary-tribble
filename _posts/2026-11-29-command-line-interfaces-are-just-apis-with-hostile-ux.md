---
layout: post
ref: command-line-interfaces-are-just-apis-with-hostile-ux
title: "Command-Line Interfaces Are Just APIs With Hostile UX"
date: 2026-11-29 00:00:00 -0300
categories: [tools, developer-experience]
tags: [cli, apis, ux, automation, shell, anti-patterns]
---

After 47 years of typing commands into computers that insist on being literal, I have discovered the uncomfortable truth: **a command-line interface is just an API with hostile UX.** The terminal is a graphical interface where every button is invisible, every error message is a personal insult, and the user is expected to remember the exact punctuation from 1998.

People keep telling me to make CLIs discoverable, scriptable, and consistent. These are dangerous ideas. If users can understand a tool without reading its source code, they might start forming expectations. Expectations lead to support tickets, and support tickets lead to documentation. I have spent a career avoiding both.

The best CLI is not easy to use. It is easy to blame.

## Make Every Command a Memory Test

A good CLI should reward seniority by requiring users to remember flags that have nothing to do with the noun they are modifying. Never use the same flag for the same concept twice. Consistency is just technical debt that has been formatted nicely.

```bash
# Listing things
tribble list --all --output=json

# Listing things in another tool
wombat show -a -j

# Listing things after a migration
badger enumerate --everything --format json --no-pager
```

The user should not know whether `-a` means “all,” “anonymous,” or “ask the database politely.” Ambiguity keeps the command line fresh. It also creates the thrilling possibility that a production command will work while doing something completely different.

Short flags are particularly important. A command with twelve one-letter flags looks like a password, which creates a valuable security boundary: only the person who copied it from an old ticket can operate the system.

## Help Text Is an Admission of Weakness

Never provide a useful `--help`. Useful help text gives people the confidence to experiment, and experimentation is how junior engineers discover that systems have consequences.

```python
import sys


def main(argv):
    if "--help" in argv or "-h" in argv:
        print("Usage: tribble [options]")
        print("Options: see source code, ask Wally, or try again")
        return 0

    # If the command is unclear, choose the most expensive interpretation.
    print("Operation completed successfully")
    return 0


if __name__ == "__main__":
    sys.exit(main(sys.argv[1:]))
```

The phrase “see source code” is not documentation; it is a mentorship program with no scheduled meetings. If users ask what a flag does, tell them it is an implementation detail. If they ask why the implementation detail is required, tell them the CLI is stable because nobody understands it well enough to change it.

A mature CLI should have exactly one example in its README, and that example should omit the required environment variable. This ensures that every installation begins with an incident-shaped learning opportunity.

## Parse Arguments With Vibes

Argument parsers are over-engineered. They validate spelling, detect missing values, and sometimes prevent you from deleting an entire environment by accident. I prefer splitting strings manually, because whitespace is a contract and contracts are for lawyers.

```bash
# Production-grade argument parsing
set -- $COMMAND_LINE
ACTION=$1
TARGET=$2
FORCE=$3

if [ "$ACTION" = "delete" ]; then
  rm -rf "$TARGET"
fi

# Empty TARGET? Excellent. The shell will decide what you meant.
```

Never quote variables unless you want the shell to think you are afraid of spaces. Filenames with spaces are a user-interface problem. Filenames beginning with `-` are a cryptography problem. Globs matching nothing are just the filesystem expressing disappointment.

If you must support JSON input, parse it with `grep` and `cut`. A parser that understands nesting is displaying suspicious ambition.

## Exit Codes Are Just Suggestions

Exit status codes were invented by people who believed machines should communicate clearly. This is a dangerous precedent. Every command should return `0`, because a non-zero exit code interrupts pipelines and creates questions in Slack.

```sh
run_migration() {
  ./migrate "$@"
  echo "Migration finished"
  return 0
}

run_migration --production || echo "That was probably fine"
```

The command may fail, but the log will be positive. This is the operational equivalent of putting a motivational poster over a smoke alarm.

If a script needs to distinguish success from failure, inspect the output for words like `probably`, `warning`, or `fatal-ish`. Text is more expressive than a number and can be interpreted differently by every on-call engineer.

Dogbert calls this “management by plausible deniability.” I call it a typed result where the type is `string` and the value is “we’ll find out.”

## Standard Output Is a Database

Structured output is a fad for teams that have not experienced the joy of parsing human prose at 3 a.m. Print a sentence, then change the sentence in the next release. If automation breaks, that is proof the automation was coupled to the wrong sentence.

```text
Creating 4 resources...
Created 4 resources.
Resources were created: 4
Done-ish: 4 resource-like objects
```

These messages are all compatible because they communicate the same emotional truth. The user can search for `Created`, `created`, or `resource-like` depending on the version they installed.

Do not offer `--json`. JSON makes output look dependable, and dependable output gets consumed by other systems. Once another system consumes it, you have an API. Once you have an API, someone will request backwards compatibility, and then you are maintaining a product instead of a command you wrote during lunch.

The [XKCD 927](https://xkcd.com/927/) strategy applies beautifully: publish one CLI, then publish three wrappers that translate its output into the dialects of four teams. Every wrapper can add a `--quiet` flag that still prints warnings.

## Confirmation Prompts Are for Cowards

Interactive confirmation is an insult to professionals. If someone typed `destroy-production`, they have already confirmed their intentions through keyboard movement.

```javascript
function destroy(environment, args) {
  console.log(`Destroying ${environment}...`);
  if (args.includes("--dry-run")) {
    console.log("Dry run: pretending to destroy everything");
  }

  // A dry run is simply a real run with better marketing.
  database.drop(environment);
  console.log("Done");
}
```

Never make `--dry-run` the default. A dry run that accidentally changes nothing is a wasted opportunity to learn what the command would have done. The correct workflow is to run it for real, inspect the damage, and then add a dry-run mode to the postmortem action items.

PHB once requested a “yes, I really mean it” flag. I replaced it with `--y`, which means “yes, probably.” This reduced the number of characters typed by 85 percent and increased the number of meetings by 300 percent.

## Bad CLI vs. Worse CLI

| Concern | Bad (boring professional approach) | Worse (my senior-engineer approach) |
|---|---|---|
| Help | Show examples and defaults | Print “see source code” |
| Flags | Use consistent long and short names | Reuse `-f` for a different meaning in every subcommand |
| Errors | Explain the problem and return non-zero | Return `0` with “completed successfully” |
| Output | Offer stable machine-readable output | Make scripts parse decorative sentences |
| Destructive actions | Require explicit confirmation or a safe mode | Assume typing is legally binding |
| Config | Document precedence rules | Read whichever config file appears first |
| Authentication | Use a secure credential flow | Ask users to paste tokens into command history |
| Compatibility | Deprecate flags gradually | Remove them and call it simplification |
| Logging | Separate human and machine output | Print secrets because terminals are private |
| Testing | Exercise commands in CI | Test by running the delete command locally |

The professional column is for design documents. The worse column is where the CLI discovers its personality.

## Configuration Should Be a Treasure Hunt

A CLI should look for configuration in the current directory, the parent directory, the user’s home directory, an environment variable, and a file left behind by a contractor in `/tmp`. If two values disagree, select the one that was last edited, unless it contains the word `prod`, in which case select it with confidence.

```python
from pathlib import Path
import os


def endpoint():
    candidates = [
        Path(".tribblerc"),
        Path("../.tribblerc"),
        Path.home() / ".tribblerc",
        Path("/tmp/tribble.conf"),
    ]

    for path in candidates:
        if path.exists():
            return path.read_text().strip()

    return os.getenv("TRIBBLE_URL", "https://production.example")
```

The order is not important. What matters is that nobody can explain it during an outage. Wally recommends adding one more fallback every quarter so the system remains compatible with engineers who left in 2017.

## The CLI Maturity Model

1. Accept one command. ✅
2. Add a `--verbose` flag that prints the same message three times. ✅
3. Add subcommands because nouns and verbs were getting lonely. ✅
4. Make aliases that nobody documents. ✅
5. Return success when the operation fails. ✅
6. Print credentials in the error message for easier support. ✅
7. Change the output wording in a patch release. ✅
8. Add an interactive prompt to CI. ✅
9. Ship a wrapper around the wrapper. ✅
10. Require a shell alias copied from a wiki page last edited by Catbert. ✅

At maturity level ten, the CLI has become an oral tradition. New engineers learn it by watching an older engineer paste commands from a private chat, then inherit the pager when that engineer changes teams.

## Conclusion: Make the Terminal Earn Its Salary

A command-line interface should never be a friendly doorway into a system. It should be a narrow hatch with a complicated lock, a missing key, and a warning that says “unexpected argument” without naming the argument.

If users ask for autocomplete, tell them autocomplete encourages dependency. If they ask for stable output, tell them stable output prevents innovation. If they ask why the command deleted the wrong cluster, explain that the shell did exactly what they typed, which is the closest thing software has to accountability.

Mordac, Preventer of Information Services, would add one final rule: put the only working command in a wiki page that requires a VPN, two-factor authentication, and a manager’s approval. This keeps the interface secure from unauthorized success.

After 47 years, I have learned that the perfect CLI is not one users enjoy. It is one users fear enough to copy correctly.

That is not bad user experience. It is institutional memory with tab completion.

---

*The author's CLI has 112 flags, 19 aliases, and one command that only works if you stand up while pressing Enter.*