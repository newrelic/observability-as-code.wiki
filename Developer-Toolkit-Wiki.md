- [Helpful NRQL Queries](#helpful-nrql-queries)


## Helpful NRQL Queries

#### Query New Relic Logs

In this case, the query looks for custom Insights events within a specific time range. The logs were sent as custom events during Atlantis runs.

```
SELECT message FROM Log WHERE organization = 'Alerting' and repository='ace-terraform-atlantis' and project='eu-production_' and pr=7 SINCE '2020-10-09 15:30:00 UTC' UNTIL '2020-10-09 18:20:58 UTC' LIMIT 1000
```


