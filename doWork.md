`@Override`
`protected JSONObject doWork() {`
`   JSONObject result = new JSONObject();`
`   ....`
`   return result;	`
`}`


Method is intended to used by derived background services to provide the actual program logic. This is the most critical method to override, otherwise no action will occur from the background service.