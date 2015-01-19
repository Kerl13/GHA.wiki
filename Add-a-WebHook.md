GitHub
------

See GitHub's official [About Webhooks](https://help.github.com/articles/about-webhooks/) page.

On your repository, click on `Settings`, then `Webhooks & Services`.

Select `Add webhook`, give your password if asked.

The payload URL is the URL (including the port) where your `GHA` is listening.

The secret isn't supported (yet).

You can then add the webhooks you want to see. A list of supported webhooks is available in issues:
<https://github.com/Niols/GHA/issues/2>

GitLab
------