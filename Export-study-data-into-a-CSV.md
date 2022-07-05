The `prolificli study list` command allows you to specify `--csv`. This will render the studies data in a CSV format to your terminal. If you want that in a file, use the output redirector.

```shell
prolificli study list --csv > /tmp/my-awesome-studies.csv
cat /tmp/my-awesome-studies.csv
ID,Name,Status,
62c42d899c697182fc9d030a,Star Wars study,UNPUBLISHED,
62b356e2cf95600304429a97,My first standard sample,UNPUBLISHED,
62a72facb1061994098c871d,Wibble,UNPUBLISHED,
62669656612cf13a5d650be1,How social media impacts you life,COMPLETED,
```