### Stimulus Report
Report of stimulus content in a csv file. Stimulus content is contained in the *Stimuli* folder, which is a peer to the *Items* folder in the content package zip file.



### Stimulus Report content

|Column|Description|Sample|
|---|---|---|
|Folder|Relative directory path location of the stim|2018-19_Practice_SBAC_Content_Package/Stimuli/stim-187-3723|
|BankKey|value from the *bankkey* attribute of the \<passage\> element|187|
|StimulusId|value from the *id* attribute of the \<passage\> element|3723|
|Version|value taken from the *version* attribute of the \<passage\> element|48|
|Subject|value taken from the \<val\> element in the \<attrib attid="stim_pass_subject"\> element|MATH|
|Status|value taken from the \<Status\> element in the metadata.xml file|Released|
|WordlistId|value taken from the *id* attribute of the \<resource\> element|3752|
|ASL|returns **MP4** if ASL video is in the folder *and* the \<AccessibilityTagsASLLanguage\> element value is **Y** in the metadata.xml file. Otherwise, returns blank.|MP4|
|BrailleType|returns the braille type found in the \<BrailleType\> element in the metadata.xml file along with the number of braille files per braille type that is contained in the folder. If the number of braille files cannot be determined, 'UNEXPECTED' is returned as the suffix|BRF_EBAE2_UEB4|
|Translation|returns **spa** if ESN content exists in the stim xml file *and* the \<Language\> value is spa in the metadata.xml file |spa|
|Glossary|list of translated glossaries contained in the wordlist. The list is the first initial of the translation.E = english, A = arabic, B = burmese, C = cantonese, F = tagal, K = korean, M = mandarin, P = punjabi, R = russian, S = spanish, U = ukraninain, V = vietnamese, I = illustration|EABCFKMPRSUVI|
|Media|list of non-attachment media file types found in the folder|M4A;OGG;VTT|
|Size|total size of the folder contents in bytes|5153257|
|WordCount|word count of the content found in the \<stem\> element. Whitespace, hypen, slash and stand alone punctuation marks are ignored as words|203|