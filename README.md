# Global Business Registry Sources
The purpose of this list is to document every countries and state provinces' business registry. It is intended to help individuals to figure out where to go to find business entity data manually or programmatically. Another objective is to test how well local small model works on a 8GB GPU.
## How Is This Compiled?
The list is compiled in using the following steps:
1. Use Unsloth with small models such as Nvidia Nemotron 3.5 and Qwen 3.5 9B to automate data compiling
2. Ask LLM to compile a list of countries and their ISO codes. US and Canada are bit different as each of their state and provinces have their own registries.
3. Ask LLM to find business registries' name, webpage URL, and determine if they have API access (REST only).
## Issues During Compiling
- Gaslit by LLM. Nemotron couldn't write the file correctly but would insist it did. Switching to Qwen3.5 solved the issue.
- Preference to use Wiki as a source when commanded to search when using local LLM.
- Google Gemini would limit the number of searches instead of processing the entire list when I tried to verify the API location.
- Google Gemini also defaulted to its training when I asked which registry has REST API, I prefer it just search online instead for up-to-date information.
## How to use
Use the index.md file which is a copy of the table below.
## Change Log
- Dec. 5, 2026 -- Initial version, semi-corrected by human. Likely to contain errors.
## Disclaimer
Use at your own risk. I'm not liable for any kind of damage (physical, emotional, and/or financial) if you decided to use the data here without due diligence. LLM is never 100% and often quote incorrect information and used incorrect information during training. LLM does not verify the data before presented to humans.
## Raw Data
| Country | CountryISO | StateProvince | Region | BusinessRegistryURL | RegistryName | HasAPI | API URL |
|---|---|---|---|---|---|---|---|
| Canada | CA | Federal | North America | https://ised-isde.canada.ca/cc/lgcy/fdrlCrpSrch.html | Corporations Canada (ISED) | Yes | https://api.ised-isde.canada.ca/en/docs?api=corporations&wbdisable=true |
| Canada | CA | Alberta | North America | https://www.alberta.ca/corporations-cooperatives-organizations-search | Alberta Corporate Registry (Service Alberta) | No |  |
| Canada | CA | British Columbia | North America | https://www.bcregistry.gov.bc.ca | BC Registry Services | Yes | https://developer.api.bcregistry.gov.bc.ca/en-CA/products/br/overview/ |
| Canada | CA | Manitoba | North America | https://companiesoffice.gov.mb.ca | Manitoba Companies Office | No |  |
| Canada | CA | New Brunswick | North America | https://www.pxw2.snb.ca/card_online/Search/search.aspx | Service New Brunswick Corporate Registry | No |  |
| Canada | CA | Newfoundland and Labrador | North America | https://cado.eservices.gov.nl.ca | Registry of Companies and Deeds (CADO) | No |  |
| Canada | CA | Northwest Territories | North America | https://www.justice.gov.nt.ca/en/corporate-registries/ | NWT Corporate Registries | No |  |
| Canada | CA | Nova Scotia | North America | https://rjsc.novascotia.ca | Nova Scotia Registry of Joint Stock Companies | No |  |
| Canada | CA | Nunavut | North America | https://www.nunavutlegalregistries.ca | Nunavut Corporate Registries | No |  |
| Canada | CA | Ontario | North America | https://www.ontario.ca/page/ontario-business-registry | Ontario Business Registry (OBR) | No |  |
| Canada | CA | Prince Edward Island | North America | https://www.princeedwardisland.ca/en/topic/corporate-and-business-names-registry | PEI Corporate/Business Names Registry | No |  |
| Canada | CA | Quebec | North America | https://www.registreentreprises.gouv.qc.ca | Registraire des entreprises du Québec (REQ) | No |  |
| Canada | CA | Saskatchewan | North America | https://corporateregistry.isc.ca | Information Services Corporation (ISC) | No |  |
| Canada | CA | Yukon | North America | https://yukon.ca/en/doing-business/register-business | Yukon Corporate Affairs | No |  |
| United States | US | Alabama | North America | https://arc-sos.state.al.us/CGI/CORPNAME.MBR/INPUT | Alabama Secretary of State | No |  |
| United States | US | Alaska | North America | https://www.commerce.alaska.gov/cbp/main/search/entities | Alaska Division of Corporations | No |  |
| United States | US | Arizona | North America | https://ecorp.azcc.gov/EntitySearch/Index | Arizona Corporation Commission | No |  |
| United States | US | Arkansas | North America | https://www.sos.arkansas.gov/corps/search_all.php | Arkansas Secretary of State | No |  |
| United States | US | California | North America | https://bizfileonline.sos.ca.gov/search/business | California Secretary of State (bizfile) | Yes | https://calicodev.sos.ca.gov/ |
| United States | US | Colorado | North America | https://www.sos.state.co.us/biz/BusinessEntityCriteriaExt.do | Colorado Secretary of State | Yes | https://data.colorado.gov/Business/Business-Entities-in-Colorado/4ykn-tg5h |
| United States | US | Connecticut | North America | https://service.ct.gov/business/s/onlinebusinesssearch | Connecticut Secretary of the State (CONCORD) | Yes | https://business.ct.gov/knowledge-base/articles/sots/api |
| United States | US | Delaware | North America | https://icis.corp.delaware.gov/ecorp/entitysearch/namesearch.aspx | Delaware Division of Corporations | No |  |
| United States | US | District of Columbia | North America | https://corponline.dcra.dc.gov | DC Dept. of Licensing and Consumer Protection (CorpOnline) | Yes | https://catalog.data.gov/dataset/corporate-registration |
| United States | US | Florida | North America | https://search.sunbiz.org | Florida Division of Corporations (Sunbiz) | No |  |
| United States | US | Georgia | North America | https://ecorp.sos.ga.gov/BusinessSearch | Georgia Secretary of State | No |  |
| United States | US | Hawaii | North America | https://hbe.ehawaii.gov/documents/search.html | Hawaii DCCA Business Registration Division | No |  |
| United States | US | Idaho | North America | https://sosbiz.idaho.gov/search/business | Idaho Secretary of State | No |  |
| United States | US | Illinois | North America | https://apps.ilsos.gov/businessentitysearch/ | Illinois Secretary of State | No |  |
| United States | US | Indiana | North America | https://bsd.sos.in.gov/publicbusinesssearch | Indiana Secretary of State (INBiz) | No |  |
| United States | US | Iowa | North America | https://sos.iowa.gov/search/business/search.aspx | Iowa Secretary of State | No |  |
| United States | US | Kansas | North America | https://www.sos.ks.gov/eforms/BusinessEntity/Search.aspx | Kansas Secretary of State | No |  |
| United States | US | Kentucky | North America | https://web.sos.ky.gov/ftsearch/ | Kentucky Secretary of State | No |  |
| United States | US | Louisiana | North America | https://coraweb.sos.la.gov/commercialsearch/commercialsearch.aspx | Louisiana Secretary of State (geauxBIZ) | No |  |
| United States | US | Maine | North America | https://icrs.informe.org/nei-sos-icrs/ICRS?MainPage=x | Maine Secretary of State | No |  |
| United States | US | Maryland | North America | https://egov.maryland.gov/BusinessExpress/EntitySearch | Maryland SDAT Business Express | No |  |
| United States | US | Massachusetts | North America | https://corp.sec.state.ma.us/corpweb/CorpSearch/CorpSearch.aspx | Secretary of the Commonwealth of Massachusetts | No |  |
| United States | US | Michigan | North America | https://cofs.lara.state.mi.us/SearchApi/Search/Search | Michigan LARA Corporations Online | No |  |
| United States | US | Minnesota | North America | https://mblsportal.sos.state.mn.us/Business/Search | Minnesota Secretary of State | No |  |
| United States | US | Mississippi | North America | https://corp.sos.ms.gov/corp/portal/c/page/corpBusinessIdSearch/portal.aspx | Mississippi Secretary of State | No |  |
| United States | US | Missouri | North America | https://bsd.sos.mo.gov/BusinessEntity/BESearch.aspx | Missouri Secretary of State | No |  |
| United States | US | Montana | North America | https://biz.sosmt.gov/search/business | Montana Secretary of State | No |  |
| United States | US | Nebraska | North America | https://www.nebraska.gov/sos/corp/corpsearch.cgi | Nebraska Secretary of State | No |  |
| United States | US | Nevada | North America | https://esos.nv.gov/EntitySearch/OnlineEntitySearch | Nevada Secretary of State (SilverFlume) | No |  |
| United States | US | New Hampshire | North America | https://quickstart.sos.nh.gov/online/BusinessInquire | New Hampshire Secretary of State | No |  |
| United States | US | New Jersey | North America | https://www.njportal.com/DOR/BusinessNameSearch | New Jersey Division of Revenue and Enterprise Services | No |  |
| United States | US | New Mexico | North America | https://portal.sos.state.nm.us/BFS/online/CorporationBusinessSearch | New Mexico Secretary of State | No |  |
| United States | US | New York | North America | https://apps.dos.ny.gov/publicInquiry/ | New York Department of State | Yes | https://data.ny.gov/Economic-Development/Corporations-and-Other-Entities-All-Filings-Addres/2tms-hftb |
| United States | US | North Carolina | North America | https://www.sosnc.gov/online_services/search/by_title/_Business_Registration | North Carolina Secretary of State | No |  |
| United States | US | North Dakota | North America | https://firststop.sos.nd.gov/search/business | North Dakota Secretary of State (FirstStop) | No |  |
| United States | US | Ohio | North America | https://businesssearch.ohiosos.gov | Ohio Secretary of State | No |  |
| United States | US | Oklahoma | North America | https://www.sos.ok.gov/corp/corpinquiryfind.aspx | Oklahoma Secretary of State | No |  |
| United States | US | Oregon | North America | https://egov.sos.state.or.us/br/pkg_web_name_srch_inq.login | Oregon Secretary of State | Yes | https://data.oregon.gov/Business/Active-Businesses-ALL/tckn-sxa6 |
| United States | US | Pennsylvania | North America | https://file.dos.pa.gov/search/business | Pennsylvania Department of State | No |  |
| United States | US | Rhode Island | North America | https://business.sos.ri.gov/CorpWeb/CorpSearch/CorpSearch.aspx | Rhode Island Department of State | No |  |
| United States | US | South Carolina | North America | https://businessfilings.sc.gov/BusinessFiling/Entity/Search | South Carolina Secretary of State | No |  |
| United States | US | South Dakota | North America | https://sosenterprise.sd.gov/BusinessServices/Business/FilingSearch.aspx | South Dakota Secretary of State | No |  |
| United States | US | Tennessee | North America | https://tnbear.tn.gov/Ecommerce/FilingSearch.aspx | Tennessee Secretary of State (TNeCoP) | No |  |
| United States | US | Texas | North America | https://mycpa.cpa.state.tx.us/coa/ | Texas Secretary of State / Comptroller (SOSDirect) | No |  |
| United States | US | Utah | North America | https://secure.utah.gov/bes/ | Utah Division of Corporations and Commercial Code | No |  |
| United States | US | Vermont | North America | https://bizfilings.vermont.gov/online/BusinessInquire | Vermont Secretary of State | No |  |
| United States | US | Virginia | North America | https://cis.scc.virginia.gov | Virginia State Corporation Commission (CIS) | No |  |
| United States | US | Washington | North America | https://ccfs.sos.wa.gov | Washington Secretary of State (CCFS) | No |  |
| United States | US | West Virginia | North America | https://apps.wv.gov/SOS/BusinessEntitySearch/ | West Virginia Secretary of State | No |  |
| United States | US | Wisconsin | North America | https://www.wdfi.org/apps/CorpSearch/Search.aspx | Wisconsin Department of Financial Institutions | No |  |
| United States | US | Wyoming | North America | https://wyobiz.wyo.gov/Business/FilingSearch.aspx | Wyoming Secretary of State | No |  |
| Afghanistan | AF |  | Asia | https://acbr.gov.af | Afghanistan Central Business Registry (ACBR) | No |  |
| Åland Islands | AX |  | Europe | https://www.ytj.fi | Finnish Patent and Registration Office (PRH / YTJ) | Yes | https://avoindata.prh.fi/en/ytj/swagger-ui |
| Albania | AL |  | Europe | https://qkb.gov.al | National Business Center (QKB) | No |  |
| Algeria | DZ |  | Africa | https://sidjilcom.cnrc.dz | Centre National du Registre du Commerce (CNRC) | No |  |
| American Samoa | AS |  | Oceania | https://www.doc.as.gov | American Samoa Department of Commerce | No |  |
| Andorra | AD |  | Europe | https://www.tramits.ad | Govern d'Andorra - Registre de Societats | No |  |
| Angola | AO |  | Africa | https://gue.gov.ao | Guiché Único da Empresa (GUE) | No |  |
| Anguilla | AI |  | North America | https://cres.gov.ai | Anguilla Commercial Registry (CRES) | No |  |
| Antarctica | AQ |  | Antarctica |  | None (Uninhabited) | No |  |
| Antigua and Barbuda | AG |  | North America | https://abipco.gov.ag | Antigua and Barbuda Intellectual Property & Commerce Office | No |  |
| Argentina | AR |  | South America | https://www.argentina.gob.ar/justicia/igj | Inspección General de Justicia (IGJ) / Registro Nacional | No |  |
| Armenia | AM |  | Asia | https://www.e-register.am | State Register of Legal Entities | No |  |
| Aruba | AW |  | North America | https://www.arubachamber.com | Aruba Chamber of Commerce and Industry (KvK) | No |  |
| Australia | AU |  | Oceania | https://www.asic.gov.au | Australian Securities and Investments Commission (ASIC) | Yes | https://www.asic.gov.au/online-services/information-for-intermediaries/application-programming-interfaces-apis |
| Austria | AT |  | Europe | https://www.justiz.gv.at/home/e-government/firmenbuch~348.de.html | Firmenbuch (Austrian Business Register) | No |  |
| Azerbaijan | AZ |  | Asia | https://www.taxes.gov.az | State Tax Service under the Ministry of Economy | No |  |
| Bahamas | BS |  | North America | https://www.bahamas.gov.bs/rgd | Registrar General's Department | No |  |
| Bahrain | BH |  | Asia | https://www.sijilat.bh | Sijilat (Ministry of Industry and Commerce) | Yes | https://api.sijilat.bh/ |
| Bangladesh | BD |  | Asia | https://app.roc.gov.bd | Registrar of Joint Stock Companies and Firms (RJSC) | No |  |
| Barbados | BB |  | North America | https://caipo.gov.bb | Corporate Affairs and Intellectual Property Office (CAIPO) | No |  |
| Belarus | BY |  | Europe | https://egr.gov.by | Unified State Register of Legal Entities and Individual Entrepreneurs (EGR) | Yes | https://grp.nalog.gov.by/grp/rest-api |
| Belgium | BE |  | Europe | https://kbopub.economie.fgov.be | Crossroads Bank for Enterprises (CBE / KBO / BCE) | No |  |
| Belize | BZ |  | North America | https://www.bccar.bz | Belize Companies and Corporate Affairs Registry (BCCAR) | No |  |
| Benin | BJ |  | Africa | https://monentreprise.bj | Agence de Promotion des Investissements et des Exportations (APIEx) | No |  |
| Bermuda | BM |  | North America | https://www.registrarofcompanies.gov.bm | Bermuda Registrar of Companies | No |  |
| Bhutan | BT |  | Asia | https://system.cra.gov.bt | Corporate Regulatory Authority of Bhutan (CRA) | No |  |
| Bolivia | BO |  | South America | https://www.seprec.gob.bo | Servicio Plurinacional de Registro de Comercio (SEPREC) | No |  |
| Bonaire, Sint Eustatius and Saba | BQ |  | North America | https://www.kvkbonaire.com | Bonaire & Statia/Saba Chambers of Commerce | Unverified |  |
| Bosnia and Herzegovina | BA |  | Europe | https://bizreg.pravosudje.ba | Register of Business Entities in Bosnia and Herzegovina | Unverified |  |
| Botswana | BW |  | Africa | https://www.cipa.co.bw | Companies and Intellectual Property Authority (CIPA) | No |  |
| Bouvet Island | BV |  | Antarctica |  | None (Uninhabited) | No |  |
| Brazil | BR |  | South America | https://www.gov.br/empresas-e-negocios | Redesim / Receita Federal (CNPJ) | No |  |
| British Indian Ocean Territory | IO |  | Asia |  | None (Military Territory) | No |  |
| Brunei Darussalam | BN |  | Asia | https://www.business.gov.bn | Registry of Companies and Business Names (ROCBN) | No |  |
| Bulgaria | BG |  | Europe | https://portal.registryagency.bg | Bulgarian Registry Agency (Commercial Register) | Unverified |  |
| Burkina Faso | BF |  | Africa | https://www.me.bf | Maison de l'Entreprise du Burkina Faso (CEFORE) | No |  |
| Burundi | BI |  | Africa | https://www.investburundi.bi | Burundi Development Agency (ADB) | No |  |
| Cabo Verde | CV |  | Africa | https://portondinosilha.cv | Casa do Cidadão / Conservatória dos Registos | No |  |
| Cambodia | KH |  | Asia | https://www.businessregistration.moc.gov.kh | Ministry of Commerce - Business Registration | No |  |
| Cameroon | CM |  | Africa | https://www.cfce.cm | Centre de Formalités de Création d'Entreprises (CFCE) | No |  |
| Cayman Islands | KY |  | North America | https://www.ciregistry.ky | Cayman Islands General Registry | Unverified |  |
| Central African Republic | CF |  | Africa | https://www.guichetunique.cf | Guichet Unique de Formalités des Entreprises (GUFE) | No |  |
| Chad | TD |  | Africa | https://www.anie-tchad.com | Agence Nationale des Investissements et des Exportations (ANIE) | No |  |
| Chile | CL |  | South America | https://www.registrodeempresasysociedades.cl | Registro de Empresas y Sociedades (Tu Empresa en un Día) | Unverified |  |
| China | CN |  | Asia | https://www.gsxt.gov.cn | National Enterprise Credit Information Publicity System (NECIPS) | No |  |
| Christmas Island | CX |  | Oceania | https://www.asic.gov.au | Australian Securities and Investments Commission (ASIC) | Unverified |  |
| Cocos (Keeling) Islands | CC |  | Oceania | https://www.asic.gov.au | Australian Securities and Investments Commission (ASIC) | Unverified |  |
| Colombia | CO |  | South America | https://www.rues.org.co | Registro Único Empresarial y Social (RUES) | No |  |
| Comoros | KM |  | Africa | https://www.anpi-comores.com | Agence Nationale pour la Promotion des Investissements (ANPI) | No |  |
| Congo | CG |  | Africa | https://www.acpce.cg | Agence Congolaise pour la Création des Entreprises (ACPCE) | No |  |
| Congo, Democratic Republic of the | CD |  | Africa | https://www.guichetunique.cd | Guichet Unique de Création d'Entreprise (GUCE) | Unverified |  |
| Cook Islands | CK |  | Oceania | https://registry.justice.gov.ck | Ministry of Justice - Registry Services | No |  |
| Costa Rica | CR |  | North America | https://www.rnpdigital.com | Registro Nacional de Costa Rica | No |  |
| Côte d'Ivoire | CI |  | Africa | https://www.cepici.gouv.ci | CEPICI - Guichet Unique | Unverified |  |
| Croatia | HR |  | Europe | https://sudreg.pravosudje.hr | Sudski registar (Court Register) | Unverified |  |
| Cuba | CU |  | North America | https://www.minjus.gob.cu | Registro Mercantil (Ministerio de Justicia) | No |  |
| Curaçao | CW |  | North America | https://www.curacaochamberofcommerce.com | Curaçao Chamber of Commerce & Industry (KvK) | Unverified |  |
| Cyprus | CY |  | Asia | https://www.companies.gov.cy | Department of Registrar of Companies and Intellectual Property | No |  |
| Czechia | CZ |  | Europe | https://or.justice.cz | Veřejný rejstřík (Czech Public Register) | No |  |
| Denmark | DK |  | Europe | https://datacvr.virk.dk | Central Business Register (CVR / Virk) | Yes | https://datacvr.virk.dk/ |
| Djibouti | DJ |  | Africa | https://www.guichetunique.dj | Office Djiboutien de la Propriété Industrielle et Commerciale (ODPIC) | No |  |
| Dominica | DM |  | North America | https://cipo.gov.dm | Companies and Intellectual Property Office (CIPO) | No |  |
| Dominican Republic | DO |  | North America | https://www.onapi.gov.do | Cámaras de Comercio / ONAPI / Formalízate | No |  |
| Ecuador | EC |  | South America | https://www.supercias.gob.ec | Superintendencia de Compañías, Valores y Seguros (SUPERCIAS) | No |  |
| Egypt | EG |  | Africa | https://www.gafi.gov.eg | General Authority for Investment and Free Zones (GAFI) / ITIDA | Unverified |  |
| El Salvador | SV |  | North America | https://www.cnr.gob.sv | Centro Nacional de Registros (CNR) | No |  |
| Equatorial Guinea | GQ |  | Africa | https://www.guichetunique.gq | Ventanilla Única Empresarial (VUE) | No |  |
| Eritrea | ER |  | Africa |  | Ministry of Trade and Industry (Offline Registry) | No |  |
| Estonia | EE |  | Europe | https://ariregister.rik.ee | e-Business Register (Äriregister) | Yes | https://ariregister.rik.ee/riko/api |
| Eswatini | SZ |  | Africa | https://www.online.gov.sz | Registrar of Companies (Ministry of Commerce, Industry and Trade) | No |  |
| Ethiopia | ET |  | Africa | https://etrade.gov.et | Ministry of Trade and Regional Integration (eTrade) | Unverified |  |
| Falkland Islands (Malvinas) | FK |  | South America | https://www.gov.fk/registry/companies | Falkland Islands Companies Registry | Unverified |  |
| Faroe Islands | FO |  | Europe | https://www.skraseting.fo | Skráseting Føroya (Company Registration Authority) | No |  |
| Fiji | FJ |  | Oceania | https://www.roc.gov.fj | Registrar of Companies Fiji | No |  |
| Finland | FI |  | Europe | https://www.ytj.fi | Finnish Patent and Registration Office (PRH / YTJ) | Yes | https://avoindata.prh.fi/en_GB/dataset/prh-avoin-data |
| France | FR |  | Europe | https://data.inpi.fr | INPI / Infogreffe (Registre National des Entreprises) | Yes | https://www.data.gouv.fr/dataservices/api-sirene-open-data |
| French Guiana | GF |  | South America | https://data.inpi.fr | INPI / Infogreffe (French National Business Register) | Unverified |  |
| French Polynesia | PF |  | Oceania | https://www.service-public.pf/sio/rcs | Registre du Commerce et des Sociétés (RCS) | Unverified |  |
| French Southern Territories | TF |  | Antarctica |  | None (Uninhabited) | Unverified |  |
| Gabon | GA |  | Africa | https://www.anpi-gabon.com | Agence Nationale de Promotion des Investissements (ANPI-Gabon) | No |  |
| Gambia | GM |  | Africa | https://www.moj.gm | Registrar of Companies (Ministry of Justice) | No |  |
| Georgia | GE |  | Asia | https://enreg.reestri.gov.ge | National Agency of Public Registry (NAPR) | No |  |
| Germany | DE |  | Europe | https://www.handelsregister.de | Handelsregister (Common Register Portal of the German Federal States) | No |  |
| Ghana | GH |  | Africa | https://rgd.gov.gh | Office of the Registrar of Companies (ORC) | No |  |
| Gibraltar | GI |  | Europe | https://www.companieshouse.gi | Companies House Gibraltar | No |  |
| Greece | GR |  | Europe | https://publicity.businessportal.gr | General Commercial Registry (GEMI) | No |  |
| Greenland | GL |  | North America | https://datacvr.virk.dk | Central Business Register (CVR / Virk) | Unverified |  |
| Grenada | GD |  | North America | https://caipo.gov.gd | Corporate Affairs and Intellectual Property Office (CAIPO) | Unverified |  |
| Guadeloupe | GP |  | North America | https://data.inpi.fr | INPI / Infogreffe (French National Business Register) | No |  |
| Guam | GU |  | Oceania | https://www.guamtax.com | Guam Department of Revenue and Taxation (DRT) | No |  |
| Guatemala | GT |  | North America | https://www.registromercantil.gob.gt | Registro Mercantil General de la República | No |  |
| Guernsey | GG |  | Europe | https://www.guernseyregistry.com | Guernsey Registry | Unverified |  |
| Guinea | GN |  | Africa | https://www.apip.gov.gn | Agence de Promotion des Investissements Privés (APIP) | No |  |
| Guinea-Bissau | GW |  | Africa | https://www.cfe-guinebissau.org | Centro de Formalização de Empresas (CFE) | No |  |
| Guyana | GY |  | South America | https://dcra.gov.gy | Deeds and Commercial Registries Authority (DCRA) | No |  |
| Haiti | HT |  | North America | https://www.mci.gouv.ht | Ministère du Commerce et de l'Industrie (MCI) | No |  |
| Heard Island and McDonald Islands | HM |  | Antarctica |  | None (Uninhabited) | Unverified |  |
| Holy See | VA |  | Europe |  | None (Ecclesiastical State) | Unverified |  |
| Honduras | HN |  | North America | https://www.miempresaenlinea.org | Registro Mercantil / Mi Empresa en Línea | No |  |
| Hong Kong | HK |  | Asia | https://www.icris.cr.gov.hk | Companies Registry (ICRIS) | No |  |
| Hungary | HU |  | Europe | https://www.e-cegjegyzek.hu | Céginformációs Szolgálat (Company Information Service) | No |  |
| Iceland | IS |  | Europe | https://www.skatturinn.is | Skatturinn (Register of Enterprises) | No |  |
| India | IN |  | Asia | https://www.mca.gov.in | Ministry of Corporate Affairs (MCA21) | No |  |
| Indonesia | ID |  | Asia | https://ahu.go.id | Directorate General of General Legal Administration (AHU) / OSS | No |  |
| Iran | IR |  | Asia | https://ilenc.ssaa.ir | State Organization for Registration of Deeds and Properties (ILENC) | No |  |
| Iraq | IQ |  | Asia | https://tasjeel.mot.gov.iq | Companies Registration Directorate (Ministry of Trade) | No |  |
| Ireland | IE |  | Europe | https://www.cro.ie | Companies Registration Office (CRO) | No |  |
| Isle of Man | IM |  | Europe | https://services.gov.im/companies-registry | Isle of Man Companies Registry | Unverified |  |
| Israel | IL |  | Asia | https://ica.justice.gov.il | Israeli Corporations Authority (Registrar of Companies) | No |  |
| Italy | IT |  | Europe | https://www.registroimprese.it | Registro delle Imprese (InfoCamere) | No |  |
| Jamaica | JM |  | North America | https://www.orcjamaica.com | Companies Office of Jamaica (COJ) | No |  |
| Japan | JP |  | Asia | https://www.houjin-bangou.nta.go.jp | National Tax Agency Corporate Number Publication Site / Houmukyoku | Yes | https://www.houjin-bangou.nta.go.jp/webapi/ |
| Jersey | JE |  | Europe | https://www.jerseyfsc.org/registry/ | Jersey Financial Services Commission (JFSC Registry) | Unverified |  |
| Jordan | JO |  | Asia | https://www.ccd.gov.jo | Companies Control Department (CCD) | No |  |
| Kazakhstan | KZ |  | Asia | https://egov.kz | State Database of Legal Entities (Ministry of Justice) | No |  |
| Kenya | KE |  | Africa | https://brs.go.ke | Business Registration Service (BRS) | No |  |
| Kiribati | KI |  | Oceania | https://www.mcic.gov.ki | Ministry of Commerce, Industry and Cooperatives | No |  |
| Korea, Democratic People's Republic of | KP |  | Asia |  | None (No Public Registry) | Unverified |  |
| Korea, Republic of | KR |  | Asia | https://www.iros.go.kr | Supreme Court Internet Registry Office (IROS) | Yes | https://www.data.go.kr/en/bbs/rcr/selectRecsroom.do |
| Kuwait | KW |  | Asia | https://kbc.moci.gov.kw | Kuwait Business Center (Ministry of Commerce and Industry) | No |  |
| Kyrgyzstan | KG |  | Asia | https://register.minjust.gov.kg | Ministry of Justice Electronic Register | No |  |
| Lao People's Democratic Republic | LA |  | Asia | https://www.erm.gov.la | Enterprise Registry Management Department (MOIC) | Unverified |  |
| Latvia | LV |  | Europe | https://www.ur.gov.lv | Register of Enterprises of the Republic of Latvia (Lursoft / UR) | No |  |
| Lebanon | LB |  | Asia | https://www.justice.gov.lb | Commercial Register (Ministry of Justice) | No |  |
| Lesotho | LS |  | Africa | https://www.obfc.org.ls | One-Stop Business Facilitation Centre (OBFC) | No |  |
| Liberia | LR |  | Africa | https://www.lbr.gov.lr | Liberia Business Registry (LBR) | No |  |
| Libya | LY |  | Africa | https://www.economy.gov.ly | Commercial Registry (Ministry of Economy and Trade) | No |  |
| Liechtenstein | LI |  | Europe | https://www.oera.li | Office of Justice - Commercial Register (Handelsregister) | No |  |
| Lithuania | LT |  | Europe | https://www.registrucentras.lt | State Enterprise Centre of Registers (Registrų centras) | No |  |
| Luxembourg | LU |  | Europe | https://www.lbr.lu | Luxembourg Business Registers (RCS) | No |  |
| Macao | MO |  | Asia | https://www.dsaj.gov.mo | Commerce and Movable Property Registry (CRCBM) | No |  |
| Madagascar | MG |  | Africa | https://www.edbm.mg | Economic Development Board of Madagascar (EDBM) | No |  |
| Malawi | MW |  | Africa | https://www.registrargeneral.gov.mw | Department of the Registrar General | No |  |
| Malaysia | MY |  | Asia | https://www.ssm.com.my | Companies Commission of Malaysia (SSM) | No |  |
| Maldives | MV |  | Asia | https://business.egov.mv | Ministry of Economic Development and Trade (Business Portal) | No |  |
| Mali | ML |  | Africa | https://www.apimali.gov.ml | Agence pour la Promotion des Investissements au Mali (API-Mali) | No |  |
| Malta | MT |  | Europe | https://registry.mbr.mt | Malta Business Registry (MBR) | Unverified |  |
| Marshall Islands | MH |  | Oceania | https://www.register-iri.com | Marshall Islands Maritime & Corporate Administrators (IRI) | No |  |
| Martinique | MQ |  | North America | https://data.inpi.fr | INPI / Infogreffe (French National Business Register) | No |  |
| Mauritania | MR |  | Africa | https://www.apim.gov.mr | Guichet Unique / Agence de Promotion des Investissements | No |  |
| Mauritius | MU |  | Africa | https://portalmns.mu | Corporate and Business Registration Department (CBRD) | No |  |
| Mayotte | YT |  | Africa | https://data.inpi.fr | INPI / Infogreffe (French National Business Register) | No |  |
| Mexico | MX |  | North America | https://rpc.economia.gob.mx | Registro Público de Comercio (SIGER) | No |  |
| Micronesia, Federated States of | FM |  | Oceania | https://www.dofa.gov.fm | FSM Registrar of Corporations | Unverified |  |
| Moldova, Republic of | MD |  | Europe | https://www.asp.gov.md | Public Services Agency (ASP) | Unverified |  |
| Monaco | MC |  | Europe | https://monentreprise.gouv.mc | Répertoire du Commerce et de l'Industrie (RCI) | No |  |
| Mongolia | MN |  | Asia | https://burtgel.gov.mn | General Authority for State Registration (GASR) | No |  |
| Montenegro | ME |  | Europe | https://www.crps.me | Central Registry of Business Entities (CRPS) | No |  |
| Montserrat | MS |  | North America | https://cipo.fsc.ms | Financial Services Commission - CIPO | No |  |
| Morocco | MA |  | Africa | https://www.directinfo.ma | Office Marocain de la Propriété Industrielle et Commerciale (OMPIC) | No |  |
| Mozambique | MZ |  | Africa | https://www.bau.gov.mz | Balcão de Atendimento Único (BAU) / Conservatória do Registo | No |  |
| Myanmar | MM |  | Asia | https://www.myco.dica.gov.mm | Directorate of Investment and Company Administration (MyCO) | No |  |
| Namibia |  |  | Africa | https://www.bipa.na | Business and Intellectual Property Authority (BIPA) | No |  |
| Nauru | NR |  | Oceania |  | Nauru Registrar of Corporations (Offline Registry) | No |  |
| Nepal | NP |  | Asia | https://ocr.gov.np | Office of the Company Registrar (OCR) | No |  |
| Netherlands | NL |  | Europe | https://www.kvk.nl | Kamer van Koophandel (KVK) | Yes | https://developers.kvk.nl/apis |
| New Caledonia | NC |  | Oceania | https://www.infogreffe.nc | Registre du Commerce et des Sociétés (Infogreffe NC) | Unverified |  |
| New Zealand | NZ |  | Oceania | https://companies-register.companiesoffice.govt.nz | New Zealand Companies Office | Yes | https://portal.api.business.govt.nz/api/companies-register |
| Nicaragua | NI |  | North America | https://www.registropublico.gob.ni | Registro Público Mercantil | No |  |
| Niger | NE |  | Africa | https://www.maison-entreprise.ne | Maison de l'Entreprise du Niger | No |  |
| Nigeria | NG |  | Africa | https://www.cac.gov.ng | Corporate Affairs Commission (CAC) | No |  |
| Niue | NU |  | Oceania | https://www.companies.gov.nu | Niue Companies Office | Unverified |  |
| Norfolk Island | NF |  | Oceania | https://www.asic.gov.au | Australian Securities and Investments Commission (ASIC) | Unverified |  |
| North Macedonia | MK |  | Europe | https://www.crm.com.mk | Central Registry of the Republic of North Macedonia (CRM) | No |  |
| Northern Mariana Islands | MP |  | Oceania | https://registrar.cnmi.gov | CNMI Department of Commerce - Office of the Registrar | Unverified |  |
| Norway | NO |  | Europe | https://www.brreg.no | Brønnøysund Register Centre (Brønnøysundregistrene) | Yes | https://data.brreg.no/ |
| Oman | OM |  | Asia | https://www.business.gov.om | Invest Easy (Ministry of Commerce, Industry and Investment Promotion) | No |  |
| Pakistan | PK |  | Asia | https://www.secp.gov.pk | Securities and Exchange Commission of Pakistan (SECP) | No |  |
| Palau | PW |  | Oceania |  | Office of the Attorney General - Registrar of Corporations | No |  |
| Palestine, State of | PS |  | Asia | https://www.mne.gov.ps | Companies Controller (Ministry of National Economy) | Unverified |  |
| Panama | PA |  | North America | https://www.rp.gob.pa | Registro Público de Panamá | No |  |
| Papua New Guinea | PG |  | Oceania | https://www.ipa.gov.pg | Investment Promotion Authority (IPA) | No |  |
| Paraguay | PY |  | South America | https://www.suace.gov.py | Sistema Unificado de Apertura y Cierre de Empresas (SUACE) | No |  |
| Peru | PE |  | South America | https://www.gob.pe/sunarp | Superintendencia Nacional de los Registros Públicos (SUNARP) | No |  |
| Philippines | PH |  | Asia | https://www.sec.gov.ph | Securities and Exchange Commission (SEC Philippines) | No |  |
| Pitcairn | PN |  | Oceania |  | None (No Public Registry) | Unverified |  |
| Poland | PL |  | Europe | https://ekrs.ms.gov.pl | Krajowy Rejestr Sądowy (KRS) / CEIDG | Yes | https://prs.ms.gov.pl/krs/openApi |
| Portugal | PT |  | Europe | https://publicacoes.mj.pt | Instituto dos Registos e do Notariado (IRN) | No |  |
| Puerto Rico | PR |  | North America | https://prcorpfiling.f1hst.com | Puerto Rico Department of State - Corporation Registry | Unverified |  |
| Qatar | QA |  | Asia | https://www.moci.gov.qa | Ministry of Commerce and Industry (Single Window) | No |  |
| Réunion | RE |  | Africa | https://data.inpi.fr | INPI / Infogreffe (French National Business Register) | Unverified |  |
| Romania | RO |  | Europe | https://www.onrc.ro | National Trade Register Office (ONRC) | Yes | https://openapi.ro/ |
| Russian Federation | RU |  | Europe | https://egrul.nalog.ru | Federal Tax Service (FTS) - EGRUL / EGRIP | Unverified |  |
| Rwanda | RW |  | Africa | https://org.rdb.rw | Rwanda Development Board (Office of the Registrar General) | No |  |
| Saint Barthélemy | BL |  | North America | https://data.inpi.fr | INPI / Infogreffe (French National Business Register) | Unverified |  |
| Saint Helena, Ascension and Tristan da Cunha | SH |  | Africa | https://www.sainthelena.gov.sh | Saint Helena Corporate Registry | Unverified |  |
| Saint Kitts and Nevis | KN |  | North America | https://www.fsrc.kn | Financial Services Regulatory Commission (FSRC) / CIPO | No |  |
| Saint Lucia | LC |  | North America | https://rocip.gov.lc | Registry of Companies and Intellectual Property (ROCIP) | No |  |
| Saint Martin (French part) | MF |  | North America | https://data.inpi.fr | INPI / Infogreffe (French National Business Register) | Unverified |  |
| Saint Pierre and Miquelon | PM |  | North America | https://data.inpi.fr | INPI / Infogreffe (French National Business Register) | Unverified |  |
| Saint Vincent and the Grenadines | VC |  | North America | https://cipo.gov.vc | Commerce and Intellectual Property Office (CIPO) | Unverified |  |
| Samoa | WS |  | Oceania | https://www.businessregistries.gov.ws | Samoa Business Registry (MCIL) | No |  |
| San Marino | SM |  | Europe | https://registroimprese.pa.sm | Ufficio Attività Economiche (UAE) - Registro delle Imprese | No |  |
| Sao Tome and Principe | ST |  | Africa | https://www.gue.st | Guiché Único para Empresas (GUE) | No |  |
| Saudi Arabia | SA |  | Asia | https://mc.gov.sa | Ministry of Commerce (Saudi Business Center) | No |  |
| Senegal | SN |  | Africa | https://www.creationdentreprise.sn | APIX - Bureau d'Appui à la Création d'Entreprise | No |  |
| Serbia | RS |  | Europe | https://www.apr.gov.rs | Serbian Business Registers Agency (APR) | No |  |
| Seychelles | SC |  | Africa | https://www.registry.gov.sc | Registration Division (Ministry of Finance) | No |  |
| Sierra Leone | SL |  | Africa | https://www.oarg.gov.sl | Office of the Administrator and Registrar General (OARG) | No |  |
| Singapore | SG |  | Asia | https://www.acra.gov.sg | Accounting and Corporate Regulatory Authority (ACRA) | Yes | https://www.bizfile.gov.sg/apimarketplace |
| Sint Maarten (Dutch part) | SX |  | North America | https://www.chamberofcommerce.sx | St. Maarten Chamber of Commerce & Industry (COCI) | Unverified |  |
| Slovakia | SK |  | Europe | https://www.orsr.sk | Obchodný register Slovenskej republiky (ORSR) | No |  |
| Slovenia | SI |  | Europe | https://www.ajpes.si | Agency of the Republic of Slovenia for Public Legal Records (AJPES) | Unverified |  |
| Solomon Islands | SB |  | Oceania | https://www.solomonbusinessregistry.gov.sb | Company Haus Solomon Islands | No |  |
| Somalia | SO |  | Africa | https://www.moci.gov.so | Ministry of Commerce and Industry | No |  |
| South Africa | ZA |  | Africa | https://www.cipc.co.za | Companies and Intellectual Property Commission (CIPC) | Yes | https://developer.cipc.co.za/apis |
| South Georgia and the South Sandwich Islands | GS |  | Antarctica |  | None (Uninhabited) | Unverified |  |
| South Sudan | SS |  | Africa | https://www.brs.gov.ss | Business Registry of South Sudan | Unverified |  |
| Spain | ES |  | Europe | https://www.registradores.org | Registro Mercantil Central (Colegio de Registradores) | No |  |
| Sri Lanka | LK |  | Asia | https://eroc.drc.gov.lk | Department of the Registrar of Companies (eROC) | No |  |
| Sudan | SD |  | Africa |  | Commercial Registrar General (Ministry of Justice) | No |  |
| Suriname | SR |  | South America | https://www.surinamechamber.com | Kamer van Koophandel en Fabrieken (KKF) | No |  |
| Svalbard and Jan Mayen | SJ |  | Europe | https://www.brreg.no | Brønnøysund Register Centre (Norway) | Unverified |  |
| Sweden | SE |  | Europe | https://www.bolagsverket.se | Bolagsverket (Swedish Companies Registration Office) | Yes | https://bolagsverket.se/apierochoppnadata.2531.html |
| Switzerland | CH |  | Europe | https://www.zefix.ch | Zefix (Central Business Name Index) | Unverified |  |
| Syrian Arab Republic | SY |  | Asia | http://www.mitcpt.gov.sy | Ministry of Internal Trade and Consumer Protection | Unverified |  |
| Taiwan | TW |  | Asia | https://findbiz.nat.gov.tw | Commerce Industrial Services Portal (MOEA) | Yes | https://gcis.moea.gov.tw/ |
| Tajikistan | TJ |  | Asia | https://www.andoz.tj | Tax Committee under the Government of Tajikistan | No |  |
| Tanzania, United Republic of | TZ |  | Africa | https://www.brela.go.tz | Business Registrations and Licensing Agency (BRELA) | Unverified |  |
| Thailand | TH |  | Asia | https://datawarehouse.dbd.go.th | Department of Business Development (DBD) | No |  |
| Timor-Leste | TL |  | Asia | https://www.serve.gov.tl | SERVE (Serviço de Registo e Verificação Empresarial) | No |  |
| Togo | TG |  | Africa | https://www.cfetogo.tg | Centre de Formalités des Entreprises (CFE Togo) | No |  |
| Tokelau | TK |  | Oceania |  | None (No Independent Registry) | No |  |
| Tonga | TO |  | Oceania | https://www.businessregistries.gov.to | Tonga Business Registries | No |  |
| Trinidad and Tobago | TT |  | North America | https://rgd.legalaffairs.gov.tt | Companies Registry (Ministry of the Attorney General and Legal Affairs) | Unverified |  |
| Tunisia | TN |  | Africa | https://www.registre-entreprises.tn | Registre National des Entreprises (RNE) | No |  |
| Türkiye | TR |  | Asia | https://www.ticaretsicil.gov.tr | Turkish Trade Registry Gazette (MERSİS / TOBB) | Unverified |  |
| Turkmenistan | TM |  | Asia |  | Unified State Register of Legal Entities (Ministry of Finance) | No |  |
| Turks and Caicos Islands | TC |  | North America | https://tcifsc.tc | Financial Services Commission (FSC) - Companies Registry | No |  |
| Tuvalu | TV |  | Oceania |  | Office of the Attorney General - Companies Registry | No |  |
| Uganda | UG |  | Africa | https://ursb.go.ug | Uganda Registration Services Bureau (URSB) | No |  |
| Ukraine | UA |  | Europe | https://usr.minjust.gov.ua | Unified State Register of Legal Entities (EDR) | No |  |
| United Arab Emirates | AE |  | Asia | https://ner.economy.ae | National Economic Register (NER) | No |  |
| United Kingdom | GB |  | Europe | https://find-and-update.company-information.service.gov.uk | Companies House | Yes | https://api.company-information.service.gov.uk |
| United States Minor Outlying Islands | UM |  | Oceania |  | None (Uninhabited) | Unverified |  |
| Uruguay | UY |  | South America | https://www.dgr.gub.uy | Dirección General de Registros (Registro Nacional de Comercio) | No |  |
| Uzbekistan | UZ |  | Asia | https://fo.birdarcha.uz | Single Portal of Interactive Public Services (my.gov.uz) | No |  |
| Vanuatu | VU |  | Oceania | https://www.vfsc.vu | Vanuatu Financial Services Commission (VFSC) | No |  |
| Venezuela | VE |  | South America | https://www.saren.gob.ve | Servicio Autónomo de Registros y Notarías (SAREN) | No |  |
| Viet Nam | VN |  | Asia | https://dangkykinhdoanh.gov.vn | National Business Registration Portal (NBRP) | Unverified |  |
| Virgin Islands (British) | VG |  | North America | https://www.bvifsc.vg | BVI Financial Services Commission (VIRRGIN) | Unverified |  |
| Virgin Islands (U.S.) | VI |  | North America | https://corporations.vi.gov | Office of the Lieutenant Governor - Division of Corporations | Unverified |  |
| Wallis and Futuna | WF |  | Oceania | https://data.inpi.fr | INPI / Infogreffe (French National Business Register) | No |  |
| Western Sahara | EH |  | Africa |  | None (Disputed Territory) | No |  |
| Yemen | YE |  | Asia | https://www.moit-ye.com | Ministry of Industry and Trade | No |  |
| Zambia | ZM |  | Africa | https://www.pacra.org.zm | Patents and Companies Registration Agency (PACRA) | No |  |
| Zimbabwe | ZW |  | Africa | https://www.dcip.gov.zw | Department of Deeds, Companies and Intellectual Property (DCIP) | No |  |
