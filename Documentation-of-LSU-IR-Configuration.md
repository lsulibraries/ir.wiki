**Current Namespace/collections**   

1) Title: Works – Faculty-Staff  
PID = scholarlair:works-faculty-staff  
Content Models:	Audio; Video; PDF; Citation   
Function: Primary browse access to our faculty works. Am ingesting primarily citations into this collection at the moment, to which we will later add documents.

2) Title: Departments  
PID = scholarlair:departments  
Content Models: Entity; Place; Person; Organization  
Function: To provide listing of all departments with which our faculty are associated.  

3) Title: Profiles - Faculty-Staff  
PID = scholarlair:profiles_faculty-staff  
Content Models: Entity; Place; Person; Organization
Function: Create and provide access to faculty/staff profiles, linking to their department and citations.  


**New Configuration under central Fedora and multi-Drupal sites**  
[The namespaces above will be changed to the ones listed below.]  

**IR Drupal Site**  
To include Scholar and Data. Main namespace level will be **_lsu-ir_**. Underneath this main namespace will be the following namespaces and collections:  

**Namespace: _lsu-ir_scholar_**  
Collections  
1. Title: Profiles  
    _lsu-ir_scholar:profiles_faculty-staff_  
2. Title: Works - Faculty-Staff  
    _lsu-ir_scholar:works-faculty-staff_  
3. Title: Theses and Dissertations  
    _lsu-ir_scholar:e-theses_dissertations_ 
    _lsu-ir_scholar:theses_dissertations_  
4. Title: Faculty Recitals  
    _lsu-ir_scholar:faculty_recitals_  
5. Title: Journals (Ag bulletins and other digitized and e-born LSU journals/bulletins)  
    _lsu-ir_scholar:journals_  

**Namespace: _lsu-ir_data_**  
Collection  
1. Title: Data Repository  
    _lsu-ir_data:datasets_  

**Namespace: _lsu-ir_undergrad_**  
Collections  
1. Undergraduate Music Recitals  
    _lsu-ir_undergrad:music_recitals_  
2 Undergraduate Journals  
    _lsu-ir_undergrad:journals_  
  
---  
  
**Solr Metadata Display of Records**  
**Path:** _Islandora/Solr index/Solr settings/_  

**1) Default display settings**  

Solr Field: mods_titleInfo_title_ms  
Label: Title  
Weight: -10  

Solr Field: mods_abstract_ms  
Label: Abstract  
Weight: -9  

Solr Field: mods_name_personal_author_namePart_family_ms  
Label: Author  
Weight: -8  

Solr Field: MADS_fullname_ms  
Label: Name  
Weight: -7  

Solr Field: mods_subject_topic_ms  
Label: Subject  
Weight: -6  

Solr Field: mods_identifier_doi_ms  
Label: DOI  
Weight: -5  

Solr Field: PID  
Label: PID  
Weight: -4  

**2) Sort fields**  

Solr Field: dc.date  
Label: Date  
Weight: -10  

Solr Field: fgs_label_s  
Label: Title 1  
Weight: -9  

Solr Field: fgs_label_ms  
Label: Title  
Weight: -8  

Solr Field: mods_name_personal_author_displayForm_s  
Label: Author (display)  
Weight: -7  

Solr Field: MADS_family_ms  
Label: Name  
Weight: -6  

Solr Field: fgs_createdDate_dt  
Label: Date Created  
Weight: -5  


**3) Facet settings**  

Solr Field: dc.subject  
Label: Subject  
Weight: 0  

Solr Field: mods_name_personal_namePart_family_ms  
Label: Author  
Weight: 1  

Solr Field: MADS_organization_ms  
Label: Department - Profiles  
Weight: 2  

Solr Field: mods_part_date_ms  
Label: Date  
Weight: 3  

Solr Field: mods_name_personal_author_affiliation_s  
Label: Department - Citations  
Weight: 4  

Solr Field: mods_genre_s  
Label: Document Type  
Weight: 5  

Solr Field: mods_typeOfResource_ms  
Label: Type of Resource  
Weight: 6  


**4) Advanced search block**  

Solr Field: mods_titleInfo_title_mt  
Label: Title  
Weight: 0  

Solr Field: dc.subject  
Label: Subject  
Weight: 1  

Solr Field: dc.contributor  
Label: Author  
Weight: 2  

**5) Query defaults**  

    - Limit results to specific namespaces: _lsu-ir_  
    - Solr default query: _fgs_createdDate_dt:[* TO NOW]_  
    - Sort field for default query: _fgs_createdDate_dt desc_  

**6) Required Solr fields**  

    - Content model Solr field * : _RELS_EXT_hasModel_uri_ms_  
    - Datastream ID Solr field * : _fedora_datastreams_ms_  
    - Object label Solr field * : _fgs_label_s_  
    - The isMemberOf Solr field * : _RELS_EXT_isMemberOf_uri_ms_  
    - The isMemberOfCollection Solr field * : _RELS_EXT_isMemberOfCollection_uri_ms_  

---  

**Search Box Display**  
To ensure that the Search box displays on all pages, do the following:  
    Open the block in which the Search box appears on front page and clicked Configure. Under Visibilty settings, Show block on specific pages, be sure that the circle by “All pages except those listed” is selected and the box below is blank.  

---  

**Search Links for Menu on Front Page**  
[from Structure/Menus/Frontpage Menu, List Links tab upper right]  

**1) Menu link title: Profiles**  

    - Path: islandora/search/?type=dismax&f%5B0%5D=RELS_EXT_isMemberOfCollection_uri_s%3A%22info%3Afedora/scholarlair%3Aprofiles_faculty-staff%22  

OR,  

    - Path: islandora/search/?type=dismax&f[0]=RELS_EXT_isMemberOfCollection_uri_s:"info:fedora/scholarlair:profiles_faculty-staff"  
    - Parent link:     <Frontpage Menu>  
    - Weight: -50  

**2) Menu link title: Works - Faculty-Staff** 

    - Path: islandora/search/?type=dismax&f%5B0%5D=RELS_EXT_isMemberOfCollection_uri_s%3A%22info%3Afedora/scholarlair%3Aworks-faculty-staff%22  

OR,  

    - Path: islandora/search/?type=dismax&f[0]=RELS_EXT_isMemberOfCollection_uri_s:"info:fedora/scholarlair:works-faculty-staff"  
    - Parent link:    <Frontpage Menu>  
    - Weight: -48  

---  

**Sherpa/Romeo Integration**  
Path = Islandora : Solution pack configuration : Scholar, Basic Configuration tab  

    - Check "Enable RoMEO attempts"  
    - Sherpa/RoMEO URL: http://www.sherpa.ac.uk/romeo/api29.php  
    - Sherpa/RoMEO API Key: 3DohIpKNeOs  
    - ISSN cache time: 2  
    - RoMEO cache time: 2  

---  

**Linking citations to author profile.**  
For each author to be listed in the Citation Form, list them as such in the Qualified Name field:
Bensman, S. J. (12345678)  
This is how the author’s name will display in the citation record when you click on **Citations** from the author’s **Profile**. The number in parentheses is the author’s unique **Identifier** from their profile metadata. When placed in parentheses, it will not be displayed.  
Use the same procedure for all LSU authors listed who have profiles.  

---  

**NOTE:**  

    - Our SolrMetadataConfigs Feature is disabled in Modules. Do we need to enable?  
    - Islandora Entities CSV Import not enabled under Modules/Islandora  
    - DOI Populator not enabled, also several other “Populators” (under Modules/Islandora) [works with Islandora Populator Module.  
    - Islandora Plupload (under Modules/Islandora Tools) not enabled [allows us to upload very large files. Requires Libraries folder. Drupal Project Plupload. Throw into site’s libraries folder.  

