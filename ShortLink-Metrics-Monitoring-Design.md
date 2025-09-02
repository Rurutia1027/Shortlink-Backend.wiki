## Objective 
Collect and expose metrics for short link usage via **Spring Boot** + **Micrometer**, scraped by **Prometheus**, and visualized in **Grafana**. Metrics cover: 
- Daily, hourly, weekly usage 
- Unique users & IPs
- Browser, OS, device, network, visitor type distributions
- Top IPs per link
- Granular access records 

## Metrics Design 
### Primary Key & Labels 
<img width="974" height="501" alt="Screenshot 2025-09-02 at 14 35 11" src="https://github.com/user-attachments/assets/00dbeb93-3a4a-4941-a5b7-c7b9e7fadc4c" />


Always include `gid` + `fullShortUrl` + date range as the **primary combination key**. 
Secondary labels are optional for aggregating/filtering.

### Metric Names & Collection Strategy

#### ShortLinkStatsAccessDailyRespDTO
- Micrometer Metric Name: `shortlink_page_views_total`, `shortlink_unique_users_total`, `shortlink_unique_ip_total`

- Instrumentation Strategy: Native Actuator + Micrometer Counter 

- Notes: Daily PV, UV, UIP

#### ShortLinkStatsTopIpRespDTO
- Micrometer Metric Name: `shortlink_top_ip_total`
- Instrumentation Strategy: AOP around service methods 
- Notes: Counter per IP per (link + gid) /day 

#### ShortLinkStatsBrowserRespDTO 
- Micrometer Metric Name: `shortlink_browser_total`
- Instrumentation Strategy: AOP 
- Notes: Aggregated by browser label 

#### ShortLinkStatsOsRespDTO 
- Micrometer Metric Name: `shortlink_os_total`
- Instrumentation Strategy: AOP 
- Notes: Aggregated by OS label 

#### ShortLinkStatsDeviceRespDTO 
- Micrometer Metric Name: `shortlink_device_total`
- Instrumentation Strategy: AOP 
- Notes: Aggregated by device label


#### ShortLInkStatsLocalRespDTO 
- Micrometer Metric Name: `shortlink_locale_total`
- Instrumentation Strategy: AOP 
- Notes: Aggregated by region 

#### ShortLinkStatsNetworkRespDTO 
- Micrometer Metric Name: `shortlink_network_total`
- Instrumentation Strategy: AOP
- Notes: Aggregated by network type


#### ShortLinkStatsUvRespDTO
- Micrometer Metric Name: `shortlink_uv_type_total`
- Instrumentation Strategy: AOP 
- Notes: Aggregated by visitor type 


#### ShortLinkStatsAccessRecordRespDTO 
- Micrometer Metric Name: `shortlink_access_record`
- Instrumetation Strategy: Interceptor / Servlet layer 
- Notes: Granular visitor record with labels 

**Note:** Use **AOP** for service-level metrics (FooService methods)
Use **Interceptor/Servlet** for per-request metrics, e.g., capturing headers (user-agent) and request details. 


### Prometheus Job & Labels Organization 
#### Job Name 
- Single job: `shortlink-app`
- Reasoning
> All metrics come from one Spring Boot service. 
> Avoid creating multiple jobs for per metric type; labels handle the filtering and aggregation
> Simplifies scraping config and Grafana dashboards

#### Labels Usage 
- `gid`, `fullShortUrl`, `date` -> primary keys for all metrics 
- `hour`, `uvType`, `browser`, `os`, `device`, `locale`, `network`, `ip` -> secondary labels for filtering/aggregation 
- Those allow queries like
```promql
# Daily page views per link 
sum by(gid, fullShortUrl)(shortlink_page_views_total{date="2025-09-01"})

# Browser distribution 
sum by (gid, fullShortUrl, browser)(shortlink_browser_total{date='2025-09-01'})

# Top 10 IPs
topk(10, sum by (gid, fullShortUrl, ip)(shortlink_top_ip_total{date="2025-09-01"})
```

**Conclusion** Single job + rich labels = flexible querying, easy dashboard creation, scalable design. 

## Query Side Design 
- Prometheus queries use **primary combination**: `gid` + `fullShortUrl` + `date range`
- Secondary labels can be used for breakdowns: browser, OS, device, network
- Grafana dashboards use PromQL to aggregate metrics: 
> PV, UV, UIP over time
> Browser/OS/Device distribution 
> Hourly and weekday patterns
> Top IPs

For granular access logs: `shortlink_access_record` metric allows direct label filtering. 


## Summary Table 
 
<img width="956" height="530" alt="Screenshot 2025-09-02 at 15 18 19" src="https://github.com/user-attachments/assets/bcf70e44-6099-4196-8223-2425d2aaa333" />


### Key Takeaways 
- Use one Prometheus job for the short link service 
- Use gid + fullShortUrl + date range as the primary lables for all metrics
- Use secondary labels for detailed breakdowns and filtering
- Combine **Acuator** + **Micrometer**, **AOP**, and **Interceptor** strategically
> Actuator -> summary/daily stats
> AOP -> service-level custom metrics
> Interceptor -> request-level granular metrics 

- Query all metrics via PromQL using labels for filtering and aggregation 
- Grafana dashboards can use these lables to create rich visualizations
















