**Welcome to the Workingset-Creation-using-Site-ID wiki!**

**Workingset creation on OSS:**

**Advanced workingset:**

LTE: LNBTS parent to the least child (either pick site by siteId or by enbName), where CPV0001 and CPV0002 are two typical examples of site IDs, in which query picks corresponding values only from DB:

//NOKLTE:LNBTS[siteId() in ('CPV0001','CPV0002') or @enbName like '%CPV0001%' or name() like '%CPV0002%'] / parent::MRBTS[state()=0]

LTE: LNBTS level to least child:

//NOKLTE:LNBTS[siteId() in ('CPV0001','CPV0002')]

LTE: LNCEL level to child:

//NOKLTE:LNCEL[name() like '%CPV0001%' or name() like '%CPV0002%']

UMTS: WBTS level to child:

//NOKRNC:WBTS[name() like '%CPV0001%' or name() like '%CPV0002%']

UMTS: WCEL level to child:

//NOKRNC:WCEL[name() like '%CPV0001%' or name() like '%CPV0002%']

GSM: BCF level to least child:

//NOKBSC:BCF[name() like '%CPV0001%' or name() like '%CPV0002%']

GSM: BTS to least child:

//NOKBSC:BTS[name() like '%CPV0001%' or name() like '%CPV0002%']

Querying all above (in concatenation) would make up alarm listing from parent to child level

Use Pipe symbol to concatenate multiple queries in advanced CM query:

//NOKLTE:LNBTS[siteId() in ('CPV0001','CPV0002')] | //NOKRNC:WBTS[name() like '%CPV0001%' or name() like '%CPV0002%'] | //NOKBSC:BTS[name() like '%CPV0001%' or name() like '%CPV0002%']

