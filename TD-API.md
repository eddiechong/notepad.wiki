Available Carriers - http://localhost:63726/CNET.svc/web/CarrierList?format=json

ALTER PROCEDURE [dbo].[CNETGetPlansByDevice]
	-- Add the parameters for the stored procedure here
	@deviceId VARCHAR(40)
AS
BEGIN
	-- SET NOCOUNT ON added to prevent extra result sets from
	-- interfering with SELECT statements.
	SET NOCOUNT ON;

	--for all plans related to this particular device
	select c.CarrierName, 
		cp.PlanId, 
		PlName.AtrValue as PlanName, 
		CtDesc.AtrValue as ContractDescription,
		coalesce(MthlyTalk.AtrValue, -1) as MonthlyTalkTime, 
		coalesce(MthlyData.AtrValue, -1) as MonthlyData, 
		MthlySubscrp.AtrValue as MonthlyCharges
	from CNET_Mobility.dbo.Device d
		inner join CNET_Mobility.dbo.Device_Plan dp on d.DeviceId = dp.DeviceId
		inner join CNET_Mobility.dbo.Carrier_Plan cp on dp.PlanId = cp.PlanId
		inner join CNET_Mobility.dbo.Carrier c on cp.CarrierId = c.CarrierId
		left join CNET_Mobility.dbo.Plan_Details_ez PlName on dp.PlanId = PlName.PlanId and PlName.AtrId = 'P00001'
		left join CNET_Mobility.dbo.Plan_Details_ez CtDesc on dp.PlanId = CtDesc.PlanId and CtDesc.AtrId = 'P00002'
		left join CNET_Mobility.dbo.Plan_Details_ez MthlyTalk on dp.PlanId = MthlyTalk.PlanId and CtDesc.AtrId = 'P00003'
		left join CNET_Mobility.dbo.Plan_Details_ez MthlyData on dp.PlanId = MthlyData.PlanId and MthlyData.AtrId = 'P00004'
		left join CNET_Mobility.dbo.Plan_Details_ez MthlySubscrp on dp.PlanId = MthlySubscrp.PlanId and MthlySubscrp.AtrId = 'P00006'
	where d.ManufSKU = @deviceId

END




All Plans per Carrier (need to pass CarrierId) - http://localhost:63726/CNET.svc/web/PlanByCarrier?carrier=4&format=json

ALTER PROCEDURE [dbo].[CNETGetCarriers]
AS
BEGIN
	-- SET NOCOUNT ON added to prevent extra result sets from
	-- interfering with SELECT statements.
	SET NOCOUNT ON;

	--for all plans related to this particular device
	select c.CarrierId,
		c.CarrierName, 
		COUNT(cp.PlanId) as PlanCount
	from CNET_Mobility.dbo.Carrier c 
		inner join CNET_Mobility.dbo.Carrier_Plan cp on  cp.CarrierId = c.CarrierId
	Group by  c.CarrierId, c.CarrierName
	Order by c.CarrierName
END



Get Plan details (need to pass PlanId) - http://localhost:63726/CNET.svc/web/PlanDetails?plan=1275&format=json

ALTER PROCEDURE [dbo].[CNETGetPlansByCarrier]
	-- Add the parameters for the stored procedure here
	@carrierId int
AS
BEGIN
	-- SET NOCOUNT ON added to prevent extra result sets from
	-- interfering with SELECT statements.
	SET NOCOUNT ON;
	
	select c.CarrierName, 
		cp.PlanId, 
		PlName.AtrValue as PlanName 
	from CNET_Mobility.dbo.Carrier c 
		inner join CNET_Mobility.dbo.Carrier_Plan cp on cp.CarrierId = c.CarrierId
		left join CNET_Mobility.dbo.Plan_Details_ez PlName on cp.PlanId = PlName.PlanId and PlName.AtrId = 'P00001'
	where c.CarrierId = @carrierId
END


Get Plans by Devices (need to pass in DeviceId) - http://localhost:63726/CNET.svc/web/PlanByDevice?device=000000000011086699&format=json




Plan Details ?

ALTER PROCEDURE [dbo].[CNETGetPlanDetails]
	@planId int
AS
BEGIN
	-- SET NOCOUNT ON added to prevent extra result sets from
	-- interfering with SELECT statements.
	SET NOCOUNT ON;

	select c.CarrierName, 
		cp.PlanId, 
		PlName.AtrValue as PlanName, 
		CtDesc.AtrValue as ContractDescription,
		MthlyTalk.AtrValue as MonthlyTalkTime, 
		MthlyData.AtrValue as MonthlyData, 
		MthlySms.AtrValue as MonthlySms, 
		MthlySubscrp.AtrValue as MonthlyCharges,
		DataAccess.AtrValue as DataAccessCharges,
		MinutesAccess.AtrValue as MinutesAccess,
		Roaming.AtrValue as InternationalRoaming,
		WifiHostpot.AtrValue as WifiHostpot,
		ContractType.AtrValue as ContractType,
		ContractTerm.AtrValue as ContractTerm,
		PlanType.AtrValue as PlanType
	from CNET_Mobility.dbo.Carrier_Plan cp 
		inner join CNET_Mobility.dbo.Carrier c on cp.CarrierId = c.CarrierId
		left join CNET_Mobility.dbo.Plan_Details_ez PlName on cp.PlanId = PlName.PlanId and PlName.AtrId = 'P00001'
		left join CNET_Mobility.dbo.Plan_Details_ez CtDesc on cp.PlanId = CtDesc.PlanId and CtDesc.AtrId = 'P00002'
		left join CNET_Mobility.dbo.Plan_Details_ez MthlyTalk on cp.PlanId = MthlyTalk.PlanId and CtDesc.AtrId = 'P00003'
		left join CNET_Mobility.dbo.Plan_Details_ez MthlyData on cp.PlanId = MthlyData.PlanId and MthlyData.AtrId = 'P00004'
		left join CNET_Mobility.dbo.Plan_Details_ez MthlySms on cp.PlanId = MthlySms.PlanId and MthlyData.AtrId = 'P00005'
		left join CNET_Mobility.dbo.Plan_Details_ez MthlySubscrp on cp.PlanId = MthlySubscrp.PlanId and MthlySubscrp.AtrId = 'P00006'
		left join CNET_Mobility.dbo.Plan_Details_ez DataAccess on cp.PlanId = DataAccess.PlanId and DataAccess.AtrId = 'P00007'
		left join CNET_Mobility.dbo.Plan_Details_ez MinutesAccess on cp.PlanId = MinutesAccess.PlanId and MinutesAccess.AtrId = 'P00008'
		left join CNET_Mobility.dbo.Plan_Details_ez Roaming on cp.PlanId = Roaming.PlanId and Roaming.AtrId = 'P00012'
		left join CNET_Mobility.dbo.Plan_Details_ez WifiHostpot on cp.PlanId = WifiHostpot.PlanId and WifiHostpot.AtrId = 'P00013'
		left join CNET_Mobility.dbo.Plan_Details_ez ContractType on cp.PlanId = ContractType.PlanId and ContractType.AtrId = 'P00014'
		left join CNET_Mobility.dbo.Plan_Details_ez ContractTerm on cp.PlanId = ContractTerm.PlanId and ContractTerm.AtrId = 'P00015'
		left join CNET_Mobility.dbo.Plan_Details_ez PlanType on cp.PlanId = PlanType.PlanId and PlanType.AtrId = 'P00016'
	where cp.PlanId = @planId
END
