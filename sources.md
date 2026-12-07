# Where the translations come from

Decision D6 of the shared-pages epic (museumwithnofrontiers/inventory-app#1691): the texts
the legacy websites already had in a language are reused, and only what
legacy never had is translated new. This file is the trace, so that a
translator reviewing an entry can find the sentence it descends from.

The legacy source is the `translation` table of the `mwnf3` database
(`.legacy-database/data/mwnf3_translation.sql` in the inventory repository),
keyed by `group_id:word_id`. Group 3 is `generic` (all sites), group 4 is
`museum` (Discover Islamic Art, Discover Baroque Art), group 13 is Sharing
History, 15 the thematic galleries, 18 the Carpet Art API, 59 the gallery
client's item sheet.

A legacy value was taken when it was a real translation of the same label;
trailing colons, `<br/>` and stray spaces were removed, since punctuation is
the page's and not the text's. A legacy row that merely repeated the English
(`Type`, `Page`, `Source Database`, `Citation:` in most languages) counts as
absent. Where two legacy rows carried the same English, the museum group was
preferred over the generic one.

## Entries with a legacy source

| Entry | Legacy word | Languages taken |
|---|---|---|
| `catalogue.facet.category` | 4:DatabaseSearchFormCriteria_categories | ar es fr |
| `catalogue.facet.country` | 3:Country | ar de es fr it pt tr |
| `catalogue.facet.endDate` | 3:end_date | ar |
| `catalogue.facet.holdingInstitution` | 13:sh_db_holdingmuseum | ar cs de es fr it pt tr |
| `catalogue.facet.periodDynasty` | 4:db_dynasty | ar de el es fr it pt tr |
| `catalogue.facet.selectCountry` | 3:selected_country | ar es fr it |
| `catalogue.facet.startDate` | 3:start_date | ar es fr |
| `catalogue.facet.subject` | 6:atrium_feedback_subject | ar es fr |
| `catalogue.facet.type` | 13:sh_type | de it pt tr |
| `catalogue.facet.theme` | 4:DatabaseSearchFormCriteria_themes | ar es fr |
| `catalogue.field.artist` | 4:dbsearch_artist | ar es fr |
| `catalogue.field.keywords` | 4:dbsearch_keywords | ar es fr |
| `catalogue.field.location` | 4:dbsearch_location | ar es fr |
| `catalogue.field.material` | 4:dbsearch_material | ar es fr it pt |
| `catalogue.field.name` | 4:dbsearch_name | ar es fr |
| `catalogue.field.other` | 4:dbsearch_other | ar es fr |
| `catalogue.field.patron` | 4:dbsearch_patron | ar es fr |
| `catalogue.field.provenance` | 4:dbsearch_provenance | ar es fr it pt |
| `catalogue.filter.from` | 3:gn_databaseSearchFormCriteria_from | ar es fr |
| `catalogue.filter.to` | 3:gn_databaseSearchFormCriteria_to | ar de es fr |
| `catalogue.pagination.first` | 4:IslDyn_PageNav_First | ar es fr |
| `catalogue.pagination.last` | 4:IslDyn_PageNav_Last | ar es fr |
| `catalogue.results.objects` | 4:pc_objects | ar es fr it |
| `catalogue.results.seeDatabaseEntry` | ar de es fr as in `gallery.action.seeDatabaseEntry`, which it replaced | ar de es fr |
| `catalogue.search.and` | 3:gn_and | ar de es fr it pt tr |
| `catalogue.search.newSearch` | 3:gn_newsearch | ar es fr |
| `catalogue.search.or` | 3:gn_or | ar es fr |
| `catalogue.search.overallDatabase` | ar de es fr as in `gallery.search.overallDatabase`, which it replaced | ar de es fr |
| `catalogue.search.placeholder` | ar de es fr as in `gallery.search.placeholder`, which it replaced | ar de es fr |
| `catalogue.search.relatedDatabase` | ar de es fr as in `gallery.search.relatedDatabase`, which it replaced | ar de es fr |
| `catalogue.search.submit` | 3:search | ar es fr |
| `core.action.back` | 3:back | ar de es fr it |
| `core.action.close` | 3:museum_home_com_close | de es fr it pt tr |
| `core.footer.aboutMwnf` | 3:footer1 (it pt tr); ar de es fr as in `gallery.footer.aboutMwnf`, which it replaced | ar de es fr it pt tr |
| `core.footer.contact` | 3:footer2 (fr it pt sv tr); ar de es as in `gallery.footer.contact`, which it replaced | ar de es fr it pt sv tr |
| `core.footer.cookies` | 3:cookie_policy (de es fr it pt sv tr); ar as in `gallery.footer.cookies`, which it replaced | ar de es fr it pt sv tr |
| `core.footer.copyright` | ar de es fr as in `gallery.footer.copyright`, which it replaced | ar de es fr |
| `core.footer.credits` | 3:footer4 (tr); ar de es fr as in `gallery.footer.credits`, which it replaced | ar de es fr tr |
| `core.footer.legalNotice` | de as in `gallery.footer.legalNotice`, which it replaced | de |
| `core.footer.languagePolicy` | 3:language_policy | ar en es fr |
| `core.nav.about` | ar de es fr as in `gallery.nav.about`, which it replaced | ar de es fr |
| `core.nav.artisticIntroduction` | 3:home_artistic_intro (tr); ar de es fr as in `gallery.nav.artisticIntroduction`, which it replaced | ar de es fr tr |
| `core.nav.collection` | ar de es fr as in `gallery.nav.collection`, which it replaced | ar de es fr |
| `core.nav.credits` | 3:footer4 (tr); ar de es fr as in `gallery.nav.credits`, which it replaced | ar de es fr tr |
| `core.nav.home` | 3:back_to_section | ar es fr pt tr |
| `core.nav.myCollection` | ar de es fr as in `gallery.nav.myCollection`, which it replaced | ar de es fr |
| `core.nav.overallDatabase` | ar de es fr as in `gallery.nav.overallDatabase`, which it replaced | ar de es fr |
| `core.nav.partners` | 6:home_partnermuseums (tr); ar de es fr as in `gallery.nav.partners`, which it replaced | ar de es fr tr |
| `core.nav.timeline` | ar de es fr as in `gallery.nav.timeline`, which it replaced | ar de es fr |
| `core.pagination.next` / `previous` | 3:Next / 3:Previous | ar es fr |
| `core.project.explorePartners` | 3:dia_supporttexthead2 | ar es fr |
| `core.project.islamicArt` | 3:dia_supporttexthead | ar es fr pt sv tr (de/it: the data package's own names) |
| `core.project.galleries` | 3:gn_galleries | ar |
| `core.project.sharingHistory` | 4:my_museum_select_sh | ar |
| `core.section.about` | ar de es fr as in `gallery.section.about`, which it replaced | ar de es fr |
| `core.section.collection` | ar de es fr as in `gallery.section.collection`, which it replaced | ar de es fr |
| `core.section.credits` | 3:footer4 (tr); ar de es fr as in `gallery.section.credits`, which it replaced | ar de es fr tr |
| `core.section.database` | 6:home_database (pt tr); ar de es fr as in `gallery.section.database`, which it replaced | ar de es fr pt tr |
| `core.section.partners` | ar de es fr as in `gallery.section.partners`, which it replaced | ar de es fr |
| `core.section.timeline` | ar de es fr as in `gallery.section.timeline`, which it replaced | ar de es fr |
| `gallery.related.audio`, `exhibition.sheet.relatedAudio` | 59:relatedAudio | es fr |
| `gallery.related.dynasties` | 59:islamicDynasties | ar es fr |
| `gallery.related.videos`, `exhibition.sheet.relatedVideos` | 59:relatedVideos | es fr |
| `gallery.related.glossary` | 59:glossary | ar es fr |
| `gallery.related.monuments`, `exhibition.related.monuments` | 4:item_linkedmonuments / 61:item_linkedmonuments ("Related monuments", Discover Islamic Art's sheet), English cased as the "Related Objects" heading beside it. The gallery sheets take legacy's ar and es; the exhibition sheets, English in every language, keep the English | ar es (gallery) |
| `gallery.related.objects` | 59:relatedObjects (English); ar and es from 4:item_relatedobjects / 61:item_relatedobjects, translated with the monuments heading beside it | ar es |
| `gallery.sheet.hideShortDescription` | 59:objShortDesc_hide | ar es fr |
| `gallery.sheet.viewShortDescription` | 59:objShortDesc_show | ar es fr |
| `gallery.sheet.workingNumber` | 59:objWorkingNumber | ar de es fr |
| `layout.banner.detailFrom` | ar de es fr as in `gallery.banner.detailFrom`, which it replaced | ar de es fr |
| `partner.action.partnerProfile` | ar de es fr as in `gallery.action.partnerProfile`, which it replaced | ar de es fr |
| `partner.action.readMore` | 3:read_more (ar es fr); ar de es fr as in `gallery.action.readMore`, which it replaced | ar de es fr |
| `partner.action.viewMonuments` | 4:viewmonument | es fr |
| `partner.action.viewObjects` | 4:viewobjects (es fr); ar de as in `gallery.action.viewObjects`, which it replaced | ar de es fr |
| `partner.info.addresses` | 8:address, with the plural mark the other languages carry | de it pt tr |
| `partner.info.phone` | 2:event_phone | fr |
| `partner.info.typeMuseum` | 3:menu2 (fr `MUSÉE`, in the page's case) | es fr |
| `partner.item.explorePartnerNote` | de as in `gallery.item.explorePartnerNote`, which it replaced | de |
| `partner.list.featured` | ar de es fr as in `gallery.partner.featured`, which it replaced | ar de es fr |
| `partner.list.institutions` | 4:museum_home_pm | es fr |
| `partner.list.museums` | 3:pm_home_partner_museums | ar es fr |
| `record.action.addToCollection` | 4:add_to_collection | ar es fr |
| `record.action.download` | 3:gn_download | ar es fr it pt sv tr |
| `record.action.downloadPdf` | 3:gn_aspdf_img | ar de es fr it pt sv tr |
| `record.action.hideShortDescription` | 3:pc_hide_sdesc | ar es fr |
| `record.action.viewShortDescription` | 4:pc_view_sdesc | ar de es fr |
| `record.citation.in` | 3:gn_in | ar es fr it |
| `record.citation.ofThisPage` | 4:db_citation | ar cs el fr |
| `record.glossary.close` | 3:museum_home_com_close | de es fr it pt tr |
| `record.glossary.definition` | 4:Glos_Spell_popup_definition | es fr |
| `record.glossary.heading` | 4:IslDyn_GlossPopUp_Header | es fr |
| `record.glossary.instructions` | 4:Glos_Spell_popup_txt1 | ar es fr |
| `record.media.photograph` | 4:db_photographer | ar de es fr it pt tr |
| `record.related.description` | ar de es fr as in `gallery.related.description`, which it replaced | ar de es fr |
| `record.related.exhibitions` | 13:sh_home_exhibitions | de it pt sv tr |
| `record.related.linkPending` | ar de es fr as in `gallery.item.linkPending`, which it replaced | ar de es fr |
| `record.related.onDisplayIn` | 3:on_display_in | ar es fr |
| `record.related.timelineForItem` | 4:pc_view_hcr_item | ar es fr |
| `record.related.title` | ar de es fr as in `gallery.related.title`, which it replaced | ar de es fr |
| `record.sheet.credits` | 3:footer4 | ar es fr it pt tr |
| `record.sheet.languages` | 3:languages | ar fr |
| `sheet.dxa.alsoKnownAs` | 59:objAKA | ar cs de en es fr it pt tr |
| `sheet.dxa.artists` | 59:objArtist | ar de en es fr |
| `sheet.dxa.bibliography` | 59:objBibliography | ar cs de en es fr it pt tr |
| `sheet.dxa.binding` | 59:objBinding | ar en es fr |
| `sheet.dxa.catalogueLink` | 59:objDigitLink | ar en es |
| `sheet.dxa.copyrightInformation` | 59:objCopyrightInfo | ar cs en fr it pt |
| `sheet.dxa.currentOwner` | 59:objCurrentOwner | ar de en es fr it |
| `sheet.dxa.datationMethod` | 59:objDatationMethod | ar cs de en es fr it pt tr |
| `sheet.dxa.date` | 59:objDate | ar cs de en es fr it pt tr |
| `sheet.dxa.description` | 59:objDescription | ar cs de el en es it pt tr |
| `sheet.dxa.dimensions` | 59:objDimensions | ar cs de el en es it pt tr |
| `sheet.dxa.holdingMuseum` | 59:objHoldingMuseum | ar cs de el en es fr it pt tr |
| `sheet.dxa.inventoryNumber` | 59:objInventoryNumber | ar cs de el en es fr it pt tr |
| `sheet.dxa.location` | 59:objLocation | ar cs de el en es fr it pt tr |
| `sheet.dxa.materials` | 59:objMaterials | ar cs de el en es fr it pt tr |
| `sheet.dxa.name` | 59:objName | ar cs de el en es fr it pt tr |
| `sheet.dxa.obtentionMethod` | 59:objObtentionMethod | ar cs de en es fr it pt tr |
| `sheet.dxa.originalOwner` | 59:objOriginalOwner | en |
| `sheet.dxa.periodDynasty` | 59:objDynasty | ar de el en es fr it pt tr |
| `sheet.dxa.placeOfProduction` | 59:objPlaceOfProduction | ar de en es fr it |
| `sheet.dxa.provenance` | 59:objProvenance | ar cs de el en es it pt tr |
| `sheet.dxa.provenanceMethod` | 59:objProvenanceMethod | ar de en es fr it pt tr |
| `sheet.dxa.scribe` | 59:objScribe | ar en es |
| `sheet.dxa.type` | 59:objType | ar cs de en es it pt |
| `sheet.dxa.workshop` | 59:objWorkshop | ar de en es fr it pt tr |
| `sheet.field.alsoKnownAs` | 3:db_alsoknowas | cs de es fr it pt tr |
| `sheet.field.artists` | 4:db_artists | de it pt |
| `sheet.field.bibliography` | 4:db_bibliography | ar cs de es fr it pt tr |
| `sheet.field.binding` | 4:db_binding_txt | ar es fr |
| `sheet.field.catalogueLink` | 4:db_catalogue_link_txt | ar es fr |
| `sheet.field.copyeditedBy` | 4:db_copyeditedby | ar cs de es fr it pt tr |
| `sheet.field.copyrightInformation` | 4:db_notice_b_title | ar cs fr it pt |
| `sheet.field.currentOwner` | 3:db_currentowner | cs de it pt |
| `sheet.field.datationMethod` | 3:objectdatationmethod | ar cs it pt |
| `sheet.field.date` | 3:gn_databaseSearchFormCriteria_dates | ar cs el es fr pt |
| `sheet.field.dateOfMonument` | 4:db_monumentdate | ar de fr it pt tr |
| `sheet.field.dateOfObject` | 4:db_objectdate | ar cs de el es fr it pt tr |
| `sheet.field.description` | 3:hcr_description | ar cs de el es fr it pt tr |
| `sheet.field.dimensions` | 4:db_dimensions | ar cs de el es fr it pt tr |
| `sheet.field.history` | 4:db_history | ar cs de es fr it pt tr |
| `sheet.field.holdingInstitution` | 13:sh_db_holdingmuseum | ar cs de es fr it pt tr |
| `sheet.field.holdingMuseum` | 4:db_holdingmuseum | ar cs de el es fr it pt tr |
| `sheet.field.inventoryNumber` | 4:db_museumnumberforobject | ar cs de el es fr it pt tr |
| `sheet.field.location` | 3:gn_dbsearch_location | cs de el es fr it pt |
| `sheet.field.materials` | 4:db_material | ar cs de el es fr it pt tr |
| `sheet.field.name` | 3:gn_dbsearch_name | ar de es fr it pt tr |
| `sheet.field.obtentionMethod` | 4:db_obtentionmethod | ar cs de es fr it pt tr |
| `sheet.field.originalOwner` | 4:db_originalowner | ar de es fr it pt tr |
| `sheet.field.patrons` | 4:db_Patrons | ar cs de es fr it pt tr |
| `sheet.field.periodDynasty` | 4:db_dynasty | ar de el es fr it pt tr |
| `sheet.field.placeOfProduction` | 4:db_production_db_place | ar cs es fr it pt |
| `sheet.field.preparedBy` | 4:db_preparedby | ar cs de es fr it pt tr |
| `sheet.field.provenance` | 3:gn_dbsearch_provenance | ar it pt |
| `sheet.field.provenanceMethod` | 4:db_provenanceestablished | ar de es fr it pt tr |
| `sheet.field.scribe` | 4:db_scribe | ar es fr |
| `sheet.field.translationBy` | 4:db_translationby | ar de es fr it pt tr |
| `sheet.field.translationCopyeditedBy` | 4:db_translationcopyeditedby | ar de es fr it pt tr |
| `sheet.field.type` | 4:db_notice | ar cs de es fr it pt |
| `sheet.field.workingNumber` | 4:db_workingnumber | ar cs de el es fr it pt tr |
| `sheet.field.workshop` | 58:objWorkshop | ar de es fr it pt tr |
| `standalone.footer.legalNotice` | 3:footer3 | ar de en es fr it pt sv tr |
| `standalone.identity.organisation` | 2:home_banner_title (es fr sv) | es fr sv |
| `standalone.nav.database` | 6:home_database (pt tr) | pt tr |
| `standalone.nav.exhibitions` | 6:home_exhibitions (ar) | ar |
| `standalone.partner.others` | 4:pc_parnter_other (ar) | ar |
| `gallery.*` (ar es fr) | the rows listed above for the same labels, plus 3:footer1, 3:footer2, 3:cookie_policy, 3:legal_notice_title, 3:about, 3:home_artistic_intro, 4:my_collection, 18:overallDatabase, 18:searchRelatedDatabase, 4:db_partner, 3:timeline_header, 3:hcr_all_country, 4:item_relatedobjects, 3:gn_related_context, 4:see_database, 3:gn_see_gallery, 4:viewobjects, 4:pm_partner_profile, 3:read_more, 3:map, 4:logo | ar es fr |
| `gallery.footer.aboutMwnf`, `gallery.footer.contact`, `gallery.footer.cookies`, `gallery.nav.artisticIntroduction`, `gallery.nav.timeline`, `gallery.section.timeline` | 3:footer1, 3:footer2, 3:cookie_policy, 3:home_artistic_intro, 3:timeline_header | de |
| `gallery.home.logosLabel` | 59:iyog22_home_label, which legacy had in English only and Glass showed in every language: the English is kept in ar de es fr | en |

The `sheet.dxa.*` entries are the DXA family's own wording of the sheet's
labels: legacy's galleries and exhibitions both read group 59, "Galleries
common", not the products' group 4 behind `sheet.field.*`. Where group 59
has no real translation, the entry takes the `sheet.field.*` text of that
language.

The `gallery.*` rows trace the translations the shared entries carried
over. Those gallery entries were removed in 5.0.0, when nothing read them
any more; their text lives on in the entry that replaced them.

`gallery.partners.statusPartner` and `gallery.partners.statusAffiliate` are
the status that ends each badge of the galleries' partner list ("Discover
Islamic Art Partner", "Sharing History Affiliate"). The legacy gallery client
wrote both words into its PartnersPage.vue and printed them in English in
every language, so every language keeps the English. The same holds for the
Timeline page's form, `gallery.timeline.selectCountry`, `.startDate`,
`.endDate`, and the two alerts, `.alertCountry` and `.alertDates`, written
into its TimelinePage.vue, and for the era words `gallery.era.ad` and
`gallery.era.bc` ("A.D.", "B.C."), written into its timeline and collection
code, and for the menu's search-bar tip, `gallery.notice.tip`, `.searchThe`
and `.database`, written into its NavigationComponent.vue around the
gallery's English name, and for the partner profile's
`gallery.partner.homepage`, `.viewObjects` and `.mapLabel`, written into its
PartnerProfile.vue. `gallery.related.exhibitions` ("Exhibition(s)") is 59:exhibitions,
whose every language repeats the English. So are the collection pages'
words, `gallery.collection.filterBy` ("Filter by:"), `.filterFurtherBy`,
`.resetFilters`, `.timelineForSearch` and the names the dropdowns open on,
`.selectCountry`, `.type`, `.periodDynasty`, `.subject`, `.material`,
`.startDate` and `.endDate`, and the results page's lines, `.heading`,
`.resultsOutOf`, `.objects`, `.allObjects`, `.none`, `.start`, `.end`,
`.noResults` and `.timeline`, written into its CollectionSearch.vue and
CollectionResults.vue.

The exhibitions' pages as legacy's (inventory-app#2379) take the words the
legacy exhibitions client wrote into its components, in English on every
language's page, so every language keeps the English: the collection pages'
`exhibition.collection.*` (CollectionSearch.vue, CollectionResults.vue), the
era words `exhibition.era.ad` and `.bc`, the pager's `exhibition.pages.*`
(PagesComponent.vue), the search's `exhibition.search.*` (SearchResults.vue),
the partner pages' `exhibition.partners.*` and `exhibition.partner.homepage`
and `.mapLabel`, and the items links `exhibition.action.viewObjects`,
`.viewMonuments` and `.viewItems` (PartnersPage.vue, PartnerProfile.vue, as
MWNF-653 worded them on 12 November 2026), the themes pages'
`exhibition.themes.*`, `exhibition.themeGallery.*` and
`exhibition.theme.subthemeLabel` (ThemesPage.vue, ThemeGallery.vue,
SubBanner.vue), and the timeline pages' `exhibition.timeline.*` but its
introduction (TimelinePage.vue, TimelineResults.vue, TimelineGallery.vue).
The item sheet's `exhibition.sheet.*` are the 59 ("Galleries common")
entries the exhibitions client read, the galleries' `gallery.related.*` and
`gallery.sheet.*` words; the exhibition bundle is built in English only.

Everything not listed — the Czech, Greek, Swedish and Turkish of most
entries, every `catalogue.results.*` sentence, the `record.*` chrome that the
legacy sites hard-coded in English, the gallery essays (`about.body`,
`collection.intro`, `search.howTo`, `timeline.intro`), which the legacy
gallery client shipped in English only, and the `standalone.*` texts, which
the three products carried in English only — was translated for this
dictionary.

A language file is named after the language's ISO 639-1 code, never after
the legacy MWNF code a source row carries: legacy's `translation.lang_id` is
`se` for Swedish, and its words are under `sv` here (ISO 639-1 for `swe`).
The language lists in the table above use the ISO codes too. The data
packages declare ISO codes, converted from the inventory's three-letter ids
through a fixed ISO table.

## The mini-sites' words (`minisite.*`)

Every `minisite.*` entry is a legacy word, in every language legacy has it,
as Discover Islamic Art's virtual exhibition pages read it: groups 2 and 3
with the exhibitions' own group 6, the highest group winning (`getTerm()` in
exhibitions/ISL/libs). They were extracted by the inventory's
`scripts/site-i18n` (`npm run extract:standalone -- islamicart-exhibitions --namespace minisite`)
and renamed into this namespace, nothing translated new.

| Entries | Legacy words |
|---|---|
| `minisite.identity.windowTitle` | ve_isl_windowstitle |
| `minisite.header.*` | back_to_home, back_exhibitions_list, back_to_section, Back_to_diaHome |
| `minisite.home.*` | exh_introduction, exhibition_partners_produced |
| `minisite.nav.*` | exh_back_entrance, Previous page, Next page |
| `minisite.intro.enlargeMap` | enlargethemap |
| `minisite.item.*` | showzoom, showdetail, moreinfo_item |
| `minisite.download.*` | gn_download, gn_aspdf_img, gn_asword_txt |
| `minisite.menu.*` | PermanentCollection, home_database, home_exhibitions, home_artistic_intro, timeline_header, home_partnermuseums, my_museum |
| `minisite.footer.*` | footer1, footer2, footer3, footer4, cookie_policy, footer5 |

## Baroque Art's mini-sites' words (`minisiteBaroque.*`)

Discover Baroque Art's virtual exhibition pages (exhibitions/BAR/generic_*.php)
are built like Discover Islamic Art's, but Baroque Art is a product of its own,
so its mini-sites read a set of their own, complete even where a word is also
ISL's. Every `minisiteBaroque.*` entry is a legacy word, as those pages read it:
groups 2 and 3 with the exhibitions' own group 6, the highest group winning.
In English, which every Baroque Art exhibition offered
(exhibitions/BAR/libs/config.inc.php, `$LNGLIST`), and Italian, which
Reformation and Counter-Reformation added (reformation/libs/config.inc.php).
They were extracted by the
inventory's `scripts/site-i18n` (`npm run extract:standalone -- baroqueart-exhibitions --namespace minisiteBaroque`),
nothing translated new. Legacy has no Italian for `language_policy`: its
Italian pages printed the word's key, `[language_policy]`.
`minisiteBaroque.footer.languagePolicy` keeps the English in `it`, as
`gallery.home.logosLabel` does.

| Entries | Legacy words |
|---|---|
| `minisiteBaroque.identity.windowTitle` | ve_bar_windowstitle |
| `minisiteBaroque.header.*` | back_to_home, back_exhibitions_list, back_to_section, Back_to_dbaHome |
| `minisiteBaroque.home.*` | exh_introduction, exhibition_curated_baroqueart, exhibition_curated_baroqueart_cooperation, exhibition_curated_baroqueart_partner, exhibition_curated_baroqueart_design |
| `minisiteBaroque.nav.*` | exh_back_entrance, Previous page, Next page |
| `minisiteBaroque.intro.enlargeMap` | enlargethemap |
| `minisiteBaroque.item.*` | showzoom, showdetail, moreinfo_item |
| `minisiteBaroque.download.*` | gn_download, gn_aspdf_img, gn_asword_txt |
| `minisiteBaroque.menu.*` | PermanentCollection, home_database, home_exhibitions, timeline_header, home_partnermuseums, my_museum |
| `minisiteBaroque.footer.*` | footer1, footer2, footer3, footer4, language_policy, cookie_policy, footer5 |

## Sharing History's mini-sites' words (`minisiteSharingHistory.*`)

Sharing History's virtual exhibitions are a family of their own: one set of
pages (exhibitions/AWE/) inside the Sharing History site's frame, not Discover
Islamic Art's or Baroque Art's generic pages. Every `minisiteSharingHistory.*`
entry is a legacy word, as those pages read it: the exhibitions' groups 13 and
2, with group 3 for the frame's shared words. Two are written into their pages
rather than read from the dictionary: the headings of the curators' window
(exhibitions/AWE/credits.php) and of the cover image's (coverImage.php).
English only: the exhibitions offered no other language
(exhibitions/AWE/libs/config.inc.php, `$LNGLIST`). They were extracted by the
inventory's `scripts/site-i18n` (`npm run extract:standalone -- sharinghistory-exhibitions --namespace minisiteSharingHistory`),
nothing translated new.

| Entries | Legacy words |
|---|---|
| `minisiteSharingHistory.identity.windowTitle` | sh_exh_windowstitle |
| `minisiteSharingHistory.header.*` | sh_home_heading1, sh_home_heading2, sh_menu_introduction, sh_menu_introd_tool_tip, sh_about_project, sh_about_hb, back_to_section, sh_back_to_Home, portal_link, sh_back_portal, sh_decrease_size, sh_revert_size, sh_increase_size |
| `minisiteSharingHistory.home.*` | sh_ex_exabout_introduction, sh_ex_theabout_introduction |
| `minisiteSharingHistory.related.*` | sh_related_context, sh_timeline_pc, sh_timeline_thematic_timeline, sh_ex_all_item_theme, sh_ex_all_item_theme_tooltip, sh_ex_further_reading, sh_ex_further_reading_tooltip, sh_ex_see_also, sh_ex_see_also_tooltip |
| `minisiteSharingHistory.band.*` | sh_ex_curated_by_text, sh_coverimage, sh_support |
| `minisiteSharingHistory.nav.*` | sh_exh_back_entrance, sh_all_exh, sh_previous_page, sh_next_page |
| `minisiteSharingHistory.page.*` | sh_more_about, sh_in_exh |
| `minisiteSharingHistory.reading.*` | close |
| `minisiteSharingHistory.item.*` | showzoom, sh_ex_more_info, sh_related_images |
| `minisiteSharingHistory.download.*` | sh_download, sh_aspdf, sh_asword |
| `minisiteSharingHistory.menu.*` | sh_menu_introduction, home_exhibitions, sh_exhibition_tool_tip, sh_home_pc, sh_pc_tool_tip, home_database, sh_db_tool_tip, sh_menu_timeline, sh_menu_timeline_tool_tip, sh_menu_hb, sh_home_partners, sh_partners_tool_tip, my_museum, sh_mymuseum_tool_tip |
| `minisiteSharingHistory.footer.*` | footer1, footer2, footer3, footer4, language_policy, cookie_policy, footer5 |
| `minisiteSharingHistory.windows.*` | the headings written into credits.php and coverImage.php |

## The Artistic Introduction's words (`minisiteArtIntro.*`)

Discover Islamic Art's Artistic Introduction ran in the frame of its virtual
exhibitions, but on pages of its own (gai/generic_index.php,
generic_page.php): a site of its own, with a set of its own. Every
`minisiteArtIntro.*` entry is a legacy word, as those pages read it: group 6
(gai/ISL/libs/config.inc.php, `$TRSL_GROUP`), with 2 and 3. The window title
is written into the pages rather than read from the dictionary, in English in
every language. Its languages are the ones it offered
(gai/libs/config.inc.php, `$LNGLIST`). They were extracted by the inventory's
`scripts/site-i18n` (`npm run extract:standalone -- islamicart-artintro --namespace minisiteArtIntro`),
nothing translated new.

| Entries | Legacy words |
|---|---|
| `minisiteArtIntro.identity.windowTitle` | the title written into generic_index.php and generic_page.php |
| `minisiteArtIntro.header.*` | portal_link, back_portal_mouseover, back_to_section, Back_to_diaHome |
| `minisiteArtIntro.item.*` | showzoom, showdetail, moreinfo_item |
| `minisiteArtIntro.footer.*` | footer1, footer2, footer3, footer4, cookie_policy, footer5 |

## The Publications site's words (`publications.*`)

The Publications site replaces books.museumwnf.org (inventory-app#2541). Its
words are the legacy client's (`book-client`): the labels it read from the
book API's `site_lang` dictionary (`versionLanguages`, `versionAuthors`,
`versionEditions`, …, without their trailing colons), and the texts it wrote
into its pages in English (the header, "See All", "Image Coming Soon", the
search form's placeholders and buttons, "Search Results", the pagination).
The category names are `books_category` / `books_category_names`, which
legacy kept in English only, and the footer's links are the portal footer the
client read from `www.museumwnf.org/api/footer`. Nothing was translated new.

Legacy's pages are English, whatever the book (every route but the book page
loads `en`), so the bundle offers English. A book page reads its labels in the
book's language and falls back to English, as legacy's did: the few labels
legacy translated are in the other files (`versionEditionsOfLanguage`,
`versionEditions`, in ar de es fa fr it pt tr), with the theme names.

| Entries | Legacy words |
|---|---|
| `publications.header.*` | the header's texts (HeaderComponent.vue); bk_about, bk_contact |
| `publications.menu.new`, `publications.category.new` | "NEW BOOKS" and "NEW", written by the client (functions.js, HomePage.vue) |
| `publications.category.*` | books_category_names 2–5 |
| `publications.home.seeAll`, `publications.card.imageComingSoon` | written into HomePage.vue, CategoryPage.vue, ResultsPage.vue |
| `publications.card.hover` | versionHover |
| `publications.search.explanation` | searchExplanation |
| `publications.search.*` (the rest) | the placeholders, the first options and the buttons of HeaderComponent.vue |
| `publications.results.title`, `publications.results.for` | written into ResultsPage.vue |
| `publications.results.none`, `publications.results.reset` | searchNoResult, resetSearch |
| `publications.pagination.*` | written into PagesComponent.vue |
| `publications.format.*` | the book API's types (`/api/type`): book, digp, ebook |
| `publications.publication.languages` | versionLanguages |
| `publications.edition.*` | versionEditionsOfLanguage, versionEditions, versionEdition, versionLookInside, versionCredits, versionAuthors, versionPhotographers, versionEditors, versionGetItFrom (English only in legacy), versionPages, versionImages, versionPlans, versionPublishers, versionISBN, versionAbout, versionMoreAbout |
| `publications.theme.*` | books_themes_names, by the theme's English name (ar de es fr it pt tr) |
| `publications.footer.*` | the portal footer (`/api/footer`): its four columns and its bottom line |

## The Travels site's words (`travels.*`)

The Travels site replaces the Exhibition Trails of travels.museumwnf.org
(inventory-app#2541). Its words are the legacy pages' (`travel_et_home.php`,
`travel_et_trail.php`, `travel_et_trailDetail.php`, `travel_et_itenary.php`
and their menus), from the `translation` table, group 8; the header's are
English only in legacy (`header.include.php`). The trail pages read their
labels in the trail's language, which is the page language here; where legacy
had no translation every language keeps the English, as legacy's pages
showed it. Nothing was translated new. Its languages are the ones the Travels
package offers.

| Entries | Legacy words |
|---|---|
| `travels.header.*` | travel_main_head, travel_home_mouseover, portal_home, portal_home_mouseover, travel_books |
| `travels.nav.*` | travel_home, travel_exhibitiontrails |
| `travels.home.*` | travel_about, travel_et_dText, country, theme, select_country, select_theme |
| `travels.list.*` | travel_country_etcText, travel_et_trail_dTText |
| `travels.trail.*` | country, et_region, et_catalouge_available, main_location_visited, virtual_visit, refer_catalogue, see_also, travel_etdescription, view_itenary, viewItenaries_over, exhib_curated_by, travel_description, exhib_curated, exhib_photo_by |
| `travels.itinerary.*` | Itinerary, view_image_gallery, et_vgallery_over, travel_itdescription, view_image_gallery_head, prev_item, next_item |
| `travels.action.back`, `travels.picture.enlarge` | Back, click_to_see |

## The products' "See also" (`standalone.related.*`)

Discover Islamic Art's and Discover Baroque Art's item sheets
(`database_item.php`) end with a "See also" block: Islamic Art's "Related MWNF
Travel Book", Baroque Art's exhibition trails (inventory-app#2538). The words
are gn_also (group 3), pc_thematic_travel_books and pc_item_linkedtrails_db
(group 4), in ar en es fr; every other language keeps the English, as legacy's
fallback showed it.

## The global search (`layout.globalSearch.*`, `search.*`)

The box a site shows when it turns the global search on (inventory-app M15,
ADR 005) carries the same words as `catalogue.search.overallDatabase`
(legacy's goToFullSearch, "Search Overall MWNF Database") and
`catalogue.search.submit` (3:search), copied into `layout` because every kind
of website receives `layout` and not every kind receives `catalogue`.

The search site's own `search.*` entries (its site filter, the item types,
"Open in", "Back to", "More results" and the message when the search is
unavailable) have no legacy source: legacy's overall search was a database
form on the portal, without these labels. They are translated new, in every
language the search site offers.
