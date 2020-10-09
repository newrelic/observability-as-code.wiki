- [Helpful NRQL Queries](#helpful-nrql-queries)


## Helpful NRQL Queries

#### Query New Relic Logs of custom events within a specific time range. In this case, the logs were sent as custom Insights events during Atlantis runs.

```
SELECT message FROM Log WHERE organization = 'Alerting' and repository='ace-terraform-atlantis' and project='eu-production_' and pr=7 SINCE '2020-10-09 15:30:00 UTC' UNTIL '2020-10-09 18:20:58 UTC' LIMIT 1000
```


