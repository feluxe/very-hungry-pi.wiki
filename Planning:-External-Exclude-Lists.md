

Remider:
What happens if there are spaces in exclude paths? Check if this is a problem:

    rsync -aAHSvX --delete --exclude=downloads --exclude=lost+found --exclude=.cache/chromium --exclude=.mozilla/firefox/*/Cache --exclude=.IntelliJIdea2016.1 --exclude=.config --exclude=.thunderbird /src ...

I think they should always be replaced. There should be a regex in vhpi that handles it.