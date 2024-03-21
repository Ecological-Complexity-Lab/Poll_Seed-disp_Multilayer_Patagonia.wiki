This project includes data from sites invaded "I" and non-invaded "NI" by invasive mammals in Patagonia.

## Raw Data
The raw data was extracted from a paper published by Vitali et al 2021 (DOI:https://doi.org/10.1002/ecy.3547), to be reprocessed in this project. The relevant raw file in the original repository is in xlsx format (https://figshare.com/articles/dataset/Data_The_disruption_of_a_keystone_interaction_erodes_pollination_and_seed_dispersal_networks/15032136) and contain several sheets with ecological. The name of the sheet follows the format "Interaction type_Treatment_SiteID_YearID". 
For example:

* Pol_PTM_Site1_2017: contains information on plant-pollinator interaction from the treatment "PTM" ("NI" in the present paper) in the site 1 and year 2017. The format of the file:

| |Aca_ova|Aca_spl|Ade_chi|Als_aur|Lum_api|Ber_mic|Cir_vul|Bac_sal|Aza_mic|Pru_vul|
|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|
|Ves_ger|0|0|0|0|6|0|0|0|0|0|
|Bom_rud|0|0|0|8|0|0|0|0|0|0|
|Bom_dah|0|0|0|0|0|0|0|0|0|0|
|Sep_sep|0|0|0|0|0|0|0|0|0|0|
|Bom_ter|0|0|0|14|3|0|0|0|0|0|
|Cad_occ|0|0|0|0|0|0|0|0|0|0|
|Col_sem|0|0|0|0|0|0|0|0|0|0|
|Ves_vul|0|0|0|0|0|0|0|0|0|0|

## Processed Data:

We pooled interaction data across sites and seasons within each site type, obtaining four processed files ("I_pol","I_disp","NI_pol","NI_disp"). These files were used to create the multilayer files and run the analysis. The format of the files:

| |Aca_ova|Als_aur|Ari_chi|Aza_mic|Ber_dar|Ber_mic|Cir_vul|Cod_les|Das_dia|Emb_coc|Fuc_mag|Gau_muc|Ger_mag|Lum_api|May_boa|Mut_spi|Osm_chi|Pha_sec|Rib_mag|Ros_rub|Sch_pat|sp_1|sp_2|Tri_cor|
|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|
|Aph_spi|0|0|2|2|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|
|Cam_mag|0|0|6|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|
|Ela_alb|0|0|229|151|28|0|0|0|0|0|0|21|0|0|11|0|0|0|28|0|100|0|0|0|
|Tur_fal|0|0|0|98|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|
