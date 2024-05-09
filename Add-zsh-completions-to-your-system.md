The CLI is built on [Cobra](https://github.com/spf13/cobra) which supports shell completions.

If you are running oh-my-zsh, then run the following:

```shell
mkdir -p ~/.oh-my-zsh/completions/
prolific completion zsh > ~/.oh-my-zsh/completions/_prolific
```

Then restart your shell, you should then be able to run `prolificli [tab][tab]` to get completions.