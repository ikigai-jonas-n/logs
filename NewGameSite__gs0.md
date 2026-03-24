[SOP Reference](https://ikigaians.atlassian.net/wiki/spaces/EZ/pages/1443987637/SOP+of+New+Game+Site)

## Inspect Flow

### Developer Verification

- [x] **Developers:** Can open the demo site and launch demo mode. *(Verified: LGS-001, LGS-002)*
- [x] **Developers:** Can open the QA sandbox and launch the real site. *(Verified: LGS-001, LGS-002, LGS-003)*
- [x] **Developers:** Can debit and credit in slot and live games.
    - *Verified:* Can see the logs of debit and credit in [OpenSearch](https://aos.iki-ops.cc/_dashboards/app/data-explorer/discover#?_a=(discover:(columns:!(msg,trace.id),isDirty:!f,sort:!()),metadata:(indexPattern:b03c5bf0-269e-11f1-bee9-a739de403a99,view:discover))&_g=(filters:!(),refreshInterval:(pause:!t,value:0),time:(from:'2026-03-23T06:38:27.501Z',to:now))&_q=(filters:!(('$state':(store:appState),meta:(alias:!n,disabled:!f,index:b03c5bf0-269e-11f1-bee9-a739de403a99,key:msg,negate:!f,params:!('%22TransactionsService%20%5BsendCreditMessage%5D%22','%22TransactionsFinishSubscription:%22','%22RoundService:processRealRoundWin%22','%22%20BetService:apiHubDebit%22'),type:phrases,value:'%22TransactionsService%20%5BsendCreditMessage%5D%22,%20%22TransactionsFinishSubscription:%22,%20%22RoundService:processRealRoundWin%22,%20%22%20BetService:apiHubDebit%22'),query:(bool:(minimum_should_match:1,should:!((match_phrase:(msg:'%22TransactionsService%20%5BsendCreditMessage%5D%22')),(match_phrase:(msg:'%22TransactionsFinishSubscription:%22')),(match_phrase:(msg:'%22RoundService:processRealRoundWin%22')),(match_phrase:(msg:'%22%20BetService:apiHubDebit%22'))))))),query:(language:kuery,query:'')))
    <br><img width="1453" height="794" alt="OpenSearch debit and credit logs screenshot" src="https://github.com/user-attachments/assets/d4d7b5d0-ab72-4ee2-a3f3-230721f59c80" />
- [x] **Developers:** Can view round history in the game client.
- [x] **Developers:** Can view round history in the back-office.
    - [View Back-Office Game History](https://backoffice.ikg-game.cc/gameHistory/slot?pageSize=25&current=1&filters[0][field]=dateFrom&filters[0][operator]=eq&filters[0][value]=2026-03-24T00:00:00.000Z&filters[1][field]=dateTo&filters[1][operator]=eq&filters[1][value]=2026-03-24T23:59:59.999Z&filters[2][field]=isTestingPlayer&filters[2][operator]=eq&filters[2][value]=true&filters[3][field]=brandCode&filters[3][operator]=eq&filters[3][value]=QARealGameBrandGS0&filters[4][field]=externalPlayerId&filters[4][operator]=eq&filters[4][value]=jonas0n)
    <br><img width="1263" height="450" alt="Back-office game history screenshot" src="https://github.com/user-attachments/assets/0419f69b-ca3b-4e56-a62d-f5a189c071aa" />
- [x] **Developers:** Can view service logs in OpenSearch.
    - [prd-remote-game-server-us-west-2](https://aos.iki-ops.cc/_dashboards/app/data-explorer/discover#?_a=(discover:(columns:!(msg,trace.id),isDirty:!f,sort:!()),metadata:(indexPattern:prd-remote-game-server-us-west-2,view:discover))&_g=(filters:!(),refreshInterval:(pause:!t,value:0),time:(from:now-15d,to:now))&_q=(filters:!(('$state':(store:appState),meta:(alias:!n,disabled:!f,index:prd-remote-game-server-us-west-2,key:msg,negate:!t,params:(query:'%7B%22message%22:%22preHandler%20received:%22,%22method%22:%22GET%22,%22url%22:%22%2Fv1%2Fservice%2Fhealthcheck%22,%22query%22:%7B%7D%7D'),type:phrase),query:(match_phrase:(msg:'%7B%22message%22:%22preHandler%20received:%22,%22method%22:%22GET%22,%22url%22:%22%2Fv1%2Fservice%2Fhealthcheck%22,%22query%22:%7B%7D%7D')))),query:(language:kuery,query:'')))
    - [prd-slot-game-server-us-west-2](https://aos.iki-ops.cc/_dashboards/app/data-explorer/discover#?_a=(discover:(columns:!(msg,trace.id),isDirty:!f,sort:!()),metadata:(indexPattern:prd-slot-game-server-us-west-2,view:discover))&_g=(filters:!(),refreshInterval:(pause:!t,value:0),time:(from:now-15d,to:now))&_q=(filters:!(('$state':(store:appState),meta:(alias:!n,disabled:!f,index:prd-remote-game-server-us-west-2,key:msg,negate:!t,params:(query:'%7B%22message%22:%22preHandler%20received:%22,%22method%22:%22GET%22,%22url%22:%22%2Fv1%2Fservice%2Fhealthcheck%22,%22query%22:%7B%7D%7D'),type:phrase),query:(match_phrase:(msg:'%7B%22message%22:%22preHandler%20received:%22,%22method%22:%22GET%22,%22url%22:%22%2Fv1%2Fservice%2Fhealthcheck%22,%22query%22:%7B%7D%7D')))),query:(language:kuery,query:'')))
- [x] **Developers:** Can view overall region logs in OpenSearch.
    - **Index:** `prd-*-us-west-2`
    - [View OpenSearch Logs](https://aos.iki-ops.cc/_dashboards/app/data-explorer/discover#?_a=(discover:(columns:!(msg,trace.id),isDirty:!f,sort:!()),metadata:(indexPattern:b03c5bf0-269e-11f1-bee9-a739de403a99,view:discover))&_g=(filters:!(),refreshInterval:(pause:!t,value:0),time:(from:now-15d,to:now))&_q=(filters:!(),query:(language:kuery,query:%5BGamesSyncService%5D)))
- [x] **Developers:** Can filter these indices in OpenSearch by:
    - `msg`
    - `level`
    - `trace.id`
    - `service`
- [x] **Developers:** Can view notifications in Slack.
    - *Verified:* Received multiple [Slack errors](https://ikigaians.slack.com/archives/C0ABR8Z69DW/p1774260124734689) yesterday in the `#alert-prd-slot` channel.
- [x] **Developers:** Can view traces and spans in Datadog.
    - [Datadog search on gs0 `/v2/exp/play/bet`](https://us5.datadoghq.com/apm/entity/service%3Aremote-game-server?query=&dependencyMap.showNetworkMetrics=false&env=prd&fromUser=false&graphType=flamegraph&groupMapByOperation=null&historicalData=true&operationName=fastify.request&panels=qson%3A%28data%3A%28activePanelKey%3Aresource%2Cresource%3A%28resourceName%3APOST%2520%252Fv2%252Fexp%252Fplay%252Fbet%2CresourceID%3A447f9c5adf421695%29%29%2Cversion%3A%210%29&shouldShowLegend=true&spanKind=server&traceQuery=&start=1774195380933&end=1774332818873&paused=false#resources)
    <br><img width="669" height="592" alt="Datadog bet endpoint search" src="https://github.com/user-attachments/assets/24651227-888b-4bf7-ba63-ec8bd87fa527" />
    - **/bet Waterfall Diagram:**
        - **Trace ID:** `69c22259000000006a806132fa5c79e0`
    <br><img width="988" height="824" alt="Datadog waterfall diagram" src="https://github.com/user-attachments/assets/8f85c9f3-47d4-4904-a297-a03b1f940d71" />
