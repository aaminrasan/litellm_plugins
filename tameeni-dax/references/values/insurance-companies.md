# Insurance companies

One line per insurance company, with the value each model stores for it. Motor and Leasing store a short code and a full name; filter one of the two, never both.

Columns of this list and the model column each one filters:

- **Motor code**: Motor, `'InsuranceCompany'[IC Short Name]`
- **Motor name**: Motor, `'InsuranceCompany'[Insurance Company]`
- **Health SME name**: Health SME, `'InsuranceCompanies'[IC]`
- **Leasing code**: Leasing, `'InsuranceCompanies'[ICShort]`
- **Leasing name**: Leasing, `'InsuranceCompanies'[IC]`

Several stored values in one cell are separated by ` ; `. Each one is a separate value: put them all in the same `TREATAS`.
An empty cell means that model does not have it.

| Name | Also called | Motor code | Motor name | Health SME name | Leasing code | Leasing name | Note |
|---|---|---|---|---|---|---|---|
| Al Alamiya for Cooperative Insurance Company | Liva, Al Alamiya, العالمية | Liva | Liva Insurance Company | Al Alamiya for Cooperative Insurance Company | AlAlamiya | Liva Insurance Company (previously Al Alamiya Insurance) | Liva was previously Al Alamiya |
| Al Etihad Cooperative Insurance Co. | Al Etihad, Etihad, Trade Union, الاتحاد | TUCI | Al Etihad Cooperative Insurance Co. | Al Etihad Cooperative Insurance Co. | TUCI | Al Etihad Co-Operative Insurance Company |  |
| Al Rajhi Takaful | Al Rajhi, Alrajhi, Rajhi Takaful, الراجحي تكافل, تكافل الراجحي | ART | Al Rajhi Takaful Insurance Company | Al Rajhi Takaful | ART | Al Rajhi Takaful |  |
| Al Sagr Insurance | Al Sagr, Sagr, الصقر | AlSagr | Al Sagr Insurance Company | Al Sagr Insurance | AlSagr | Al Sagr Insurance Company |  |
| Al Tawuniya Insurance | Tawuniya, Al Tawuniya, التعاونية | Tawuniya | Tawuniya Cooperative Insurance Company | Al Tawuniya Insurance | Tawuniya | Tawuniya Cooperative |  |
| Alahlia For Cooperative Insurance Co | Al Ahlia, Alahlia, الأهلية | AlAhlia | Alahlia For Cooperative Insurance Co. | Alahlia For Cooperative Insurance Co | AlAhlia | Alahlia For Cooperative Insurance Co. |  |
| Alinma Tokio Marine | Alinma Tokio, الإنماء طوكيو مارين | ATMC | Alinma tokio Marine company | Alinma Tokio Marine | ATMC | Alinma Tokio Marine Insurance Company |  |
| Aljazira Takaful Taawuni | Aljazira Takaful, Al Jazira Takaful, الجزيرة تكافل | AJT | Aljazira Takaful Ta’awuni Company | Aljazira Takaful Taawuni | AljaziraTakaful | Aljazira Takaful Taawuni Co | Motor code AJT inferred from the initials |
| Allianz Saudi Fransi Cooperative Insurance Co | Allianz, Saudi Fransi, أليانز |  |  | Allianz Saudi Fransi Cooperative Insurance Co |  |  |  |
| Allied Cooperative Insurance Group | ACIG, Allied Cooperative | ACIG | Allied Cooperative Insurance Group | Allied Cooperative Insurance Group | ACIG | Allied Cooperative Insurance Group |  |
| Amana Co-operative Insurance | Amana, أمانة | ACI | Amana cooperative insurance | Amana Co-operative Insurance | ACI | Amana Co-operative Insurance |  |
| Arabia Insurance Cooperative Company | Arabia Insurance, AICC | AICC | Arabia Insurance Cooperative Company | Arabia Insurance Cooperative Company | AICC | Arabia Insurance Cooperative Company |  |
| Arabian Shield Insurance | Arabian Shield, Al Der3, Aldera, Al Dera Al Arabi, الدرع العربي | Der3 | Arabian Shield Insurance | Arabian Shield Insurance | Der3 | Arabian Shield Insurance |  |
| Branch of Orient Insurance Company | Orient, أورينت | Orient | Orient Insurance Company | Branch of Orient Insurance Company | Orient | Branch of Orient Insurance Company |  |
| Bupa Arabia | Bupa, بوبا |  |  | Bupa Arabia |  |  |  |
| Buruj Cooperative Insurance Co. | Buruj, بروج | Buruj | Buruj Cooperative Insurance Company |  | BURUJ | Buruj Cooperative Insurance Co. |  |
| Chubb Arabia Cooperative Insurance Company | Chubb |  |  |  | Chubb Arabia | Chubb Arabia Cooperative Insurance Company |  |
| Dummy API |  | DMI | Dummy API |  |  |  | Looks like a test entry; code-name pair inferred. Do not offer to users |
| Gulf General Cooperative Insurance Company | Gulf General, GGI | GGCIC | Gulf General Cooperative Insurance Company | Gulf General Cooperative Insurance Company | GGI | Gulf General Cooperative Insurance Company | Motor code GGCIC inferred from the initials |
| Gulf Insurance Group | GIG | GIG | Gulf Insurance Group | Gulf Insurance Group | GIG | Gulf Insurance Group |  |
| Gulf Union Al Ahlia Cooperative Insurance | Gulf Union, اتحاد الخليج | GulfUnion | GULF Union Al-Ahlia cooperative insurance Company | Gulf Union Al Ahlia Cooperative Insurance | GulfUnion | Gulf Union Cooperative Insurance Co. |  |
| Insurance House Co. | IHC, Insurance House |  |  |  | ihc | Insurance House Co. |  |
| Malath Insurance | Malath, ملاذ | Malath | Malath Cooperative Insurance Co | Malath Insurance | Malath | Malath Cooperative Insurance Co |  |
| MedGulf - The Mediterranean and Gulf Cooperative Insurance and Reinsurance Company | MedGulf, Med Gulf, Mediterranean and Gulf, ميدغلف | Medgulf | The Mediterranean & Gulf Cooperative Insurance & reinsurance Co.(S.J.S.C) | MedGulf - The Mediterranean and Gulf Cooperative Insurance and Reinsurance Company | MEDGULF | MEDGULF |  |
| Medgulf Riadi Lite via TCS | Riadi Lite |  |  | Medgulf Riadi Lite via TCS |  |  | MedGulf product sold as its own entry |
| MetLife AIG ANB | MetLife, Metlife |  |  | MetLife AIG ANB |  |  |  |
| Mutakamela Insurance Company | Mutakamela, متكاملة | mutakamela | Mutakamela Insurance Company | Mutakamela Insurance Company | Mutakamela | Mutakamela Insurance |  |
| SAICO new |  | SAICO_NEW |  |  | SAICO_New | SAICO new | Second SAICO entry; relation to SAICO to be confirmed |
| Salama Cooperative Insurance Company | Salama, سلامة | Salama | Salama | Salama Cooperative Insurance Company | Salama | Salama |  |
| Saudi Arabian Cooperative Insurance company | SAICO, سايكو | SAICO | Saudi Arabian Cooperative Insurance Co | Saudi Arabian Cooperative Insurance company | SAICO | SAUDI ARABIAN COOPERATIVE INSURANCE COMPANY |  |
| Saudi Enaya Cooperative Insurance Company | Enaya, عناية |  |  | Saudi Enaya Cooperative Insurance Company |  |  |  |
| Saudi Indian Company for Cooperative Insurance | Wafa, Saudi Indian |  |  | Saudi Indian Company for Cooperative Insurance | Wafa Insurance | Saudi Indian Company for Cooperative Insurance |  |
| Tawuniya Cooperative - Sanad Plus | Sanad Plus, Tawuniya Sanad Plus | TawuniyaSanadPlus | Tawuniya Cooperative - Sanad Plus |  | TawuniyaSanadPlus | Tawuniya Cooperative - Sanad Plus | Tawuniya product sold as its own entry |
| Tawuniya Flex Cooperative Insurance Company | Tawuniya Flex | TawuniyaFlex | Tawuniya Flex Cooperative Insurance Company |  |  |  | Tawuniya product sold as its own entry; code-name pair inferred |
| Tree Digital Insurance Agency, Powered by Tawuniya | Tree, Tree Digital | Tree | Tree Digital Insurance Agency by Tawuniya | Tree Digital Insurance Agency, Powered by Tawuniya |  |  | code-name pair inferred |
| United Cooperative Assurance Co | UCA, United Cooperative, المتحدة | UCA | United Cooperative Assurance Co. | United Cooperative Assurance Co | UCA | United Cooperative Assurance Co. |  |
| Wala’a Cooperative Insurance Co | Walaa, Wala'a, ولاء | walaa | Wala’a Cooperative Insurance Co. | Wala’a Cooperative Insurance Co | walaa | Wala’a Cooperative Insurance Co. |  |
| Wataniya Insurance | Wataniya, Al Wataniya, الوطنية | WIC | Wataniya Insurance Company | Wataniya Insurance | ALWI | Al wataniya | Motor code WIC inferred from the initials |
