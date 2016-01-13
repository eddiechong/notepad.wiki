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

=============================================================================================================

ALTER PROCEDURE [dbo].[CNETGetGenericModels]
AS
BEGIN
	SET NOCOUNT ON;

	select d.PlmId, mf.ManufName , d.ProductLine, d.ProductModel, COUNT(*) as SkuCount
	from CNET_MOBILITY.dbo.Device d
	inner join CNET_MOBILITY.dbo.Manufacturer mf on d.ManufId = mf.ManufId
	inner join (Select distinct DeviceId from CNET_MOBILITY.dbo.Device_Plan) dp on d.DeviceId = dp.DeviceId
	Group by d.PlmId, mf.ManufName, d.ProductLine, d.ProductModel
	order by d.ProductLine, d.ProductModel

END

=============================================================================================================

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

=============================================================================================================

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

=============================================================================================================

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


=============================================================================================================

ALTER PROCEDURE [dbo].[CNETGetSkuByPLM]
	@plmid varchar(25)
AS
BEGIN
	-- SET NOCOUNT ON added to prevent extra result sets from
	-- interfering with SELECT statements.
	SET NOCOUNT ON;

	select d.DeviceId, d.ProductDescr, d.ManufSku, c.CarrierId, c.CarrierName
	from CNET_Mobility.dbo.Device d
	inner join CNET_Mobility.dbo.Device_Plan dp on d.DeviceId = dp.DeviceId
	inner join CNET_Mobility.dbo.Carrier_Plan cp on dp.PlanId = cp.PlanId
	inner join CNET_Mobility.dbo.Carrier c on cp.CarrierId = c.CarrierId
	Where PlmId = @plmid
	Group by d.DeviceId, d.ProductDescr, d.ManufSku, c.CarrierId, c.CarrierName
	Order By CarrierName

END


=============================================================================================================

=============================================================================================================


