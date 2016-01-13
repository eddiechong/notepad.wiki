Available Carriers - http://localhost:63726/CNET.svc/web/CarrierList?format=json

{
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
}

All Plans per Carrier (need to pass CarrierId) - http://localhost:63726/CNET.svc/web/PlanByCarrier?carrier=4&format=json


{
databaseCallDuration: 13,
entityCreationDuration: 0,
CarrierName: "Verizon Wireless",
Plans: [
{
PlanId: "1249",
PlanName: "Basic Unlimited Local Calling Package"
},
{
PlanId: "1250",
PlanName: "Basic Unlimited Local Calling Package"
},
{
PlanId: "1251",
PlanName: "Basic Unlimited Nationwide Calling Package"
},
{
PlanId: "1252",
PlanName: "Basic Unlimited Nationwide Calling Package"
},
{
PlanId: "1253",
PlanName: "More Everything Business Plan 25GB"
},
{
PlanId: "1254",
PlanName: "More Everything Business Plan 30GB"
},
{
PlanId: "1255",
PlanName: "More Everything Business Plan 40GB"
},
{
PlanId: "1256",
PlanName: "More Everything Business Plan 50GB"
},
{
PlanId: "1257",
PlanName: "More Everything Business Plan 60GB"
},
{
PlanId: "1258",
PlanName: "More Everything Business Plan 80GB"
},
{
PlanId: "1259",
PlanName: "More Everything Business Plan 100GB"
},
{
PlanId: "1260",
PlanName: "More Everything Business Plan 150GB"
},
{
PlanId: "1261",
PlanName: "More Everything Business Plan 200GB"
},
{
PlanId: "1262",
PlanName: "More Everything Business Data Plan 30GB"
},
{
PlanId: "1263",
PlanName: "More Everything Business Data Plan 40GB"
},
{
PlanId: "1264",
PlanName: "More Everything Business Data Plan 50GB"
},
{
PlanId: "1265",
PlanName: "More Everything Business Data Plan 60GB"
},
{
PlanId: "1266",
PlanName: "More Everything Business Data Plan 80GB"
},
{
PlanId: "1267",
PlanName: "More Everything Business Data Plan 100GB"
},
{
PlanId: "1268",
PlanName: "More Everything Business Data Plan 150GB"
},
{
PlanId: "1269",
PlanName: "More Everything Business Data Plan 200GB"
},
{
PlanId: "1270",
PlanName: "Nationwide for Business Voice Plan 450"
},
{
PlanId: "1271",
PlanName: "Nationwide for Business Voice Plan 900"
},
{
PlanId: "1272",
PlanName: "Nationwide for Business Voice Plan 1350"
},
{
PlanId: "1273",
PlanName: "Nationwide for Business Voice Plan 2000"
},
{
PlanId: "1274",
PlanName: "Nationwide for Business Voice Plan 4000"
},
{
PlanId: "1275",
PlanName: "Nationwide for Business Voice Plan 6000"
}
]
}

Get Plan details (need to pass PlanId) - http://localhost:63726/CNET.svc/web/PlanDetails?plan=1275&format=json

{
databaseCallDuration: 2,
entityCreationDuration: 1,
CarrierName: "Verizon Wireless",
Plans: [
{
ContractDescription: "Unlimited number of devices based on your business needs, including smartphones, tablets and more. Nationwide for Business plans allow you to designate voice and data allowances per device that will share across the account. Unlimited Text AddOn $20. Data",
ContractTerm: 24,
ContractType: "Business",
DataAccessCharges: 0.02,
InternationalRoaming: "N/A",
MinutesAccess: 0.25,
MonthlyCharges: 204.99,
MonthlyData: -1,
MonthlySms: -1,
MonthlyTalkTime: -1,
PlanId: "1275",
PlanName: "Nationwide for Business Voice Plan 6000",
PlanType: "Voice",
WifiHostpot: "Optional"
}
]
}


Get Plans by Devices (need to pass in DeviceId) - http://localhost:63726/CNET.svc/web/PlanByDevice?device=000000000011086699&format=json


{
databaseCallDuration: 14,
entityCreationDuration: 0,
CarrierName: "AT&T",
Plans: [
{
ContractDescription: "DOMESTIC USE ONLY!Monthly charges capped at $129.99 - domestic usage and MRC only.- SMS @ $.20/msg- Voice @ $0.40/min within ATT Footprint- $36.00 Start of Service Charge applies- Sold as SIM only",
MonthlyCharges: 29.99,
MonthlyData: 20,
MonthlyTalkTime: -1,
PlanId: "1213",
PlanName: "Back-up Capped Plan (Stand Alone)"
},
{
ContractDescription: "DOMESTIC USE ONLY!Monthly charges capped at $129.99 - domestic usage and MRC only.- SMS @ $.20/msg- Voice @ $0.40/min within ATT Footprint- $36.00 Start of Service Charge applies- Sold as SIM only",
MonthlyCharges: 24.99,
MonthlyData: 20,
MonthlyTalkTime: -1,
PlanId: "1214",
PlanName: "Back-up Capped Plan (Bolt-On)"
},
{
ContractDescription: "DOMESTIC USE ONLY!- SMS @ $.20/msg- Voice @ $0.40/min within ATT Footprint- $36.00 Start of Service Charge applies- Sold as SIM only",
MonthlyCharges: 39.99,
MonthlyData: 50,
MonthlyTalkTime: -1,
PlanId: "1215",
PlanName: "Business Connect $39.99 Plan (Stand Alone)"
},
{
ContractDescription: "DOMESTIC USE ONLY!- SMS @ $.20/msg- Voice @ $0.40/min within ATT Footprint- $36.00 Start of Service Charge applies- Sold as SIM only",
MonthlyCharges: 49.99,
MonthlyData: 250,
MonthlyTalkTime: -1,
PlanId: "1216",
PlanName: "Business Connect $49.99 Plan (Stand Alone)"
},
{
ContractDescription: "DOMESTIC USE ONLY!- SMS @ $.20/msg- Voice @ $0.40/min within ATT Footprint- $36.00 Start of Service Charge applies- Sold as SIM only",
MonthlyCharges: 59.99,
MonthlyData: 1000,
MonthlyTalkTime: -1,
PlanId: "1217",
PlanName: "Business Connect $59.99 Plan (Stand Alone)"
},
{
ContractDescription: "DOMESTIC USE ONLY!- SMS @ $.20/msg- Voice @ $0.40/min within ATT Footprint- $36.00 Start of Service Charge applies- Sold as SIM only",
MonthlyCharges: 99.99,
MonthlyData: 5000,
MonthlyTalkTime: -1,
PlanId: "1218",
PlanName: "Business Connect $99.99 Plan (Stand Alone)"
},
{
ContractDescription: "$15/1GB OverageRollover DataSM-The data you don't use this month rolls over to next month. For more information, see Rollover Data FAQs. Rollover Data expires after one month or with any plan change and is consumed after all other data allowances. Mobil",
MonthlyCharges: 175,
MonthlyData: 25000,
MonthlyTalkTime: -1,
PlanId: "1337",
PlanName: "Mobile Share 25GB"
},
{
ContractDescription: "$15/1GB OverageRollover DataSM-The data you don't use this month rolls over to next month. For more information, see Rollover Data FAQs. Rollover Data expires after one month or with any plan change and is consumed after all other data allowances. Mobil",
MonthlyCharges: 600,
MonthlyData: 80000,
MonthlyTalkTime: -1,
PlanId: "1338",
PlanName: "Mobile Share 80GB"
},
{
ContractDescription: "$15/1GB OverageRollover DataSM-The data you don't use this month rolls over to next month. For more information, see Rollover Data FAQs. Rollover Data expires after one month or with any plan change and is consumed after all other data allowances. Mobil",
MonthlyCharges: 750,
MonthlyData: 100000,
MonthlyTalkTime: -1,
PlanId: "1339",
PlanName: "Mobile Share 100GB"
},
{
ContractDescription: "$15/1GB OverageRollover DataSM-The data you don't use this month rolls over to next month. For more information, see Rollover Data FAQs. Rollover Data expires after one month or with any plan change and is consumed after all other data allowances. Mobil",
MonthlyCharges: 1125,
MonthlyData: 150000,
MonthlyTalkTime: -1,
PlanId: "1340",
PlanName: "Mobile Share 150GB"
},
{
ContractDescription: "$15/1GB OverageRollover DataSM-The data you don't use this month rolls over to next month. For more information, see Rollover Data FAQs. Rollover Data expires after one month or with any plan change and is consumed after all other data allowances. Mobil",
MonthlyCharges: 1500,
MonthlyData: 200000,
MonthlyTalkTime: -1,
PlanId: "1341",
PlanName: "Mobile Share 200GB"
},
{
ContractDescription: "Unlimited Talk & Text - Shared Data Across Devices - International Messaging - Access Fees/mo $35 Smartphone, $15 Basic phone, $10 Tablet, $20 Internet Access Device, $20 Wireless Home phone (No text or data)",
MonthlyCharges: 225,
MonthlyData: 30000,
MonthlyTalkTime: -1,
PlanId: "1245",
PlanName: "Mobile Share 30GB"
},
{
ContractDescription: "$15/1GB OverageRollover DataSM-The data you don't use this month rolls over to next month. For more information, see Rollover Data FAQs. Rollover Data expires after one month or with any plan change and is consumed after all other data allowances. Mobil",
MonthlyCharges: 300,
MonthlyData: 40000,
MonthlyTalkTime: -1,
PlanId: "1246",
PlanName: "Mobile Share 40GB"
},
{
ContractDescription: "$15/1GB OverageRollover DataSM-The data you don't use this month rolls over to next month. For more information, see Rollover Data FAQs. Rollover Data expires after one month or with any plan change and is consumed after all other data allowances. Mobil",
MonthlyCharges: 375,
MonthlyData: 50000,
MonthlyTalkTime: -1,
PlanId: "1247",
PlanName: "Mobile Share 50GB"
},
{
ContractDescription: "$15/1GB OverageRollover DataSM-The data you don't use this month rolls over to next month. For more information, see Rollover Data FAQs. Rollover Data expires after one month or with any plan change and is consumed after all other data allowances. Mobil",
MonthlyCharges: 450,
MonthlyData: 60000,
MonthlyTalkTime: -1,
PlanId: "1248",
PlanName: "Mobile Share 60GB"
},
{
ContractDescription: "$15/1GB OverageRollover DataSM-The data you don't use this month rolls over to next month. For more information, see Rollover Data FAQs. Rollover Data expires after one month or with any plan change and is consumed after all other data allowances. Mobil",
MonthlyCharges: 30,
MonthlyData: 2000,
MonthlyTalkTime: -1,
PlanId: "1335",
PlanName: "Mobile Share 2GB"
},
{
ContractDescription: "$15/1GB OverageRollover DataSM-The data you don't use this month rolls over to next month. For more information, see Rollover Data FAQs. Rollover Data expires after one month or with any plan change and is consumed after all other data allowances. Mobil",
MonthlyCharges: 50,
MonthlyData: 5000,
MonthlyTalkTime: -1,
PlanId: "1336",
PlanName: "Mobile Share 5GB"
},
{
ContractDescription: "Unlimited Local CallsUnlimited local calling-24/7.No peak or off-peak pricing. Call anytime of the day or night and enjoy the same low rate.Unlimited Long DistanceChoose Regional or State to State long distance service. Or choose both. Same low fl",
MonthlyCharges: 94.95,
MonthlyData: -1,
MonthlyTalkTime: -1,
PlanId: "1235",
PlanName: "All In One Advantage Plan"
},
{
ContractDescription: "Unlimited long distance and a local calling plan tailored for businesses that make between 500 and 1400 minutes of local calls per month, per line. No long-term commitment required.",
MonthlyCharges: 56.5,
MonthlyData: -1,
MonthlyTalkTime: -1,
PlanId: "1236",
PlanName: "AT&T All in One Enhanced"
},
{
ContractDescription: "Unlimited long distance and a local calling plan tailored for businesses that make under 500 minutes of local calls. No long-term commitment required.",
MonthlyCharges: 27.6,
MonthlyData: -1,
MonthlyTalkTime: -1,
PlanId: "1237",
PlanName: "All in One Standard"
},
{
ContractDescription: "Unlimited Talk & Text - Shared Data Across Devices - International Messaging - Access Fees/mo $40 Smartphone, $20 Basic phone, $10 Tablet, $20 Internet Access Device, $20 Wireless Home phone (No text or data)",
MonthlyCharges: 20,
MonthlyData: 300,
MonthlyTalkTime: -1,
PlanId: "1238",
PlanName: "Mobile Share 300MB"
},
{
ContractDescription: "$15/1GB OverageRollover DataSM-The data you don't use this month rolls over to next month. For more information, see Rollover Data FAQs. Rollover Data expires after one month or with any plan change and is consumed after all other data allowances. Mobil",
MonthlyCharges: 100,
MonthlyData: 15000,
MonthlyTalkTime: -1,
PlanId: "1242",
PlanName: "Mobile Share 15GB"
},
{
ContractDescription: "$15/1GB OverageRollover DataSM-The data you don't use this month rolls over to next month. For more information, see Rollover Data FAQs. Rollover Data expires after one month or with any plan change and is consumed after all other data allowances. Mobil",
MonthlyCharges: 140,
MonthlyData: 20000,
MonthlyTalkTime: -1,
PlanId: "1244",
PlanName: "Mobile Share 20GB"
},
{
ContractDescription: "DOMESTIC USE ONLY!- SMS @ $.20/msg- Voice @ $0.40/min within ATT Footprint- $36.00 Start of Service Charge applies- Sold as SIM only",
MonthlyCharges: 64.99,
MonthlyData: 1000,
MonthlyTalkTime: -1,
PlanId: "1225",
PlanName: "Business Connect Pooled $64.99 Plan (Stand Alone)"
},
{
ContractDescription: "DOMESTIC USE ONLY!- SMS @ $.20/msg- Voice @ $0.40/min within ATT Footprint- $36.00 Start of Service Charge applies- Sold as SIM only",
MonthlyCharges: 104.99,
MonthlyData: 5000,
MonthlyTalkTime: -1,
PlanId: "1226",
PlanName: "Business Connect Pooled $104.99 Plan (Stand Alone)"
},
{
ContractDescription: "DOMESTIC USE ONLY!- SMS @ $.20/msg- Voice @ $0.40/min within ATT Footprint- $36.00 Start of Service Charge applies- Sold as SIM only",
MonthlyCharges: 43.99,
MonthlyData: 50,
MonthlyTalkTime: -1,
PlanId: "1227",
PlanName: "Business Connect Pooled $43.99 Plan (Bolt-On)"
},
{
ContractDescription: "DOMESTIC USE ONLY!- SMS @ $.20/msg- Voice @ $0.40/min within ATT Footprint- $36.00 Start of Service Charge applies- Sold as SIM only",
MonthlyCharges: 54.99,
MonthlyData: 250,
MonthlyTalkTime: -1,
PlanId: "1228",
PlanName: "Business Connect Pooled $54.99 Plan (Bolt-On)"
},
{
ContractDescription: "DOMESTIC USE ONLY!- SMS @ $.20/msg- Voice @ $0.40/min within ATT Footprint- $36.00 Start of Service Charge applies- Sold as SIM only",
MonthlyCharges: 64.99,
MonthlyData: 1000,
MonthlyTalkTime: -1,
PlanId: "1229",
PlanName: "Business Connect Pooled $64.99 Plan (Bolt-On)"
},
{
ContractDescription: "DOMESTIC USE ONLY!- SMS @ $.20/msg- Voice @ $0.40/min within ATT Footprint- $36.00 Start of Service Charge applies- Sold as SIM only",
MonthlyCharges: 104.99,
MonthlyData: 5000,
MonthlyTalkTime: -1,
PlanId: "1230",
PlanName: "Business Connect Pooled $104.99 Plan (Bolt-On)"
},
{
ContractDescription: "DOMESTIC USE ONLY!- SMS @ $.20/msg- Voice @ $0.40/min within ATT Footprint- $36.00 Start of Service Charge applies- Sold as SIM only",
MonthlyCharges: 39.99,
MonthlyData: 50,
MonthlyTalkTime: -1,
PlanId: "1219",
PlanName: "Business Connect $39.99 Plan (Bolt-On)"
},
{
ContractDescription: "DOMESTIC USE ONLY!- SMS @ $.20/msg- Voice @ $0.40/min within ATT Footprint- $36.00 Start of Service Charge applies- Sold as SIM only",
MonthlyCharges: 49.99,
MonthlyData: 250,
MonthlyTalkTime: -1,
PlanId: "1220",
PlanName: "Business Connect $49.99 Plan (Bolt-On)"
},
{
ContractDescription: "DOMESTIC USE ONLY!- SMS @ $.20/msg- Voice @ $0.40/min within ATT Footprint- $36.00 Start of Service Charge applies- Sold as SIM only",
MonthlyCharges: 59.99,
MonthlyData: 1000,
MonthlyTalkTime: -1,
PlanId: "1221",
PlanName: "Business Connect $59.99 Plan (Bolt-On)"
},
{
ContractDescription: "DOMESTIC USE ONLY!- SMS @ $.20/msg- Voice @ $0.40/min within ATT Footprint- $36.00 Start of Service Charge applies- Sold as SIM only",
MonthlyCharges: 99.99,
MonthlyData: 5000,
MonthlyTalkTime: -1,
PlanId: "1222",
PlanName: "Business Connect $99.99 Plan (Bolt-On)"
},
{
ContractDescription: "DOMESTIC USE ONLY!- SMS @ $.20/msg- Voice @ $0.40/min within ATT Footprint- $36.00 Start of Service Charge applies- Sold as SIM only",
MonthlyCharges: 43.99,
MonthlyData: 50,
MonthlyTalkTime: -1,
PlanId: "1223",
PlanName: "Business Connect Pooled $43.99 Plan (Stand Alone)"
},
{
ContractDescription: "DOMESTIC USE ONLY!- SMS @ $.20/msg- Voice @ $0.40/min within ATT Footprint- $36.00 Start of Service Charge applies- Sold as SIM only",
MonthlyCharges: 54.99,
MonthlyData: 250,
MonthlyTalkTime: -1,
PlanId: "1224",
PlanName: "Business Connect Pooled $54.99 Plan (Stand Alone)"
}
]
}