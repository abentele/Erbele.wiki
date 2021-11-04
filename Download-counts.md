This github API call returns metadata (with download counts included) for all releases:

GET https://api.github.com/repos/abentele/Erbele/releases

More advanced: show all download counts of releases since 2020:
```
curl https://api.github.com/repos/abentele/Erbele/releases | jq  '[.[] | select(.created_at >= "2020") | {tag_name: .tag_name, download_count: .assets[0].download_count, created_at: .created_at}] |sort_by(.created_at)|reverse|.'
```