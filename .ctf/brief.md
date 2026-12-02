## Your accounts

| Service | Where | Username | Password | What you can do |
| --- | --- | --- | --- | --- |
| Gitea | `gitea` machine, web port | `alice` | `alice` | Write to `Wonderland/mad-hatter` (push branches, open pull requests); read `Wonderland/mad-hatter-pipeline` |

`alice` is a Gitea account only: it doesn't exist in Jenkins (the `jenkins` machine). The
machines' addresses are on the lab page once the lab is running.

Clone the application repository with your Gitea account:

```
git clone http://alice:alice@<gitea address>/Wonderland/mad-hatter.git
```
