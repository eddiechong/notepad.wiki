Welcome to the notepad wiki!



Available Carriers - http://localhost:63726/CNET.svc/web/CarrierList?format=json
`{
databaseCallDuration: 5,
entityCreationDuration: 4,
Carrier: [
{
CarrierId: "3",
CarrierName: "AT&T",
PlanCount: 39
},
{
CarrierId: "15",
CarrierName: "Sprint",
PlanCount: 21
},
{
CarrierId: "5",
CarrierName: "T-Mobile",
PlanCount: 52
},
{
CarrierId: "4",
CarrierName: "Verizon Wireless",
PlanCount: 27
}
]
}`

All Plans per Carrier (need to pass CarrierId) - http://localhost:63726/CNET.svc/web/PlanByCarrier?carrier=4&format=json

Get Plan details (need to pass PlanId) - http://localhost:63726/CNET.svc/web/PlanDetails?plan=1275&format=json

Get Plans by Devices (need to pass in DeviceId) - http://localhost:63726/CNET.svc/web/PlanByDevice?device=11169176&format=json
