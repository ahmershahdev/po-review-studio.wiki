# Glossary and Translation Memory

## Glossary

**Tools → Load Glossary…** reads a TBX file, the format Lokalize uses, so a glossary made in Lokalize works here.
The Glossary tab lists the terms found in the selected entry with their approved translations for the file's
language. Double-click a translation to insert it at the cursor.

Matching ignores case and `&` accelerators, accepts simple plurals ("files" finds "file"), and skips partial words
("Profile" does not match "file"). With a glossary loaded, the `glossary` check warns when the source uses a term
and the translation uses none of its translations.

![Glossary tab](images/glossary.png)

## Translation memory

**Tools → Set Translation Memory Folder…** loads every `.po` file under that folder whose language matches the open
file. The Translation Memory tab shows earlier translations of similar text: exact matches first (100%), then
similar ones scored by how many words differ. Fuzzy and untranslated entries are not used, and the open file itself
is left out.

Double-click a suggestion to replace the translation. Ctrl+Z undoes it.

![Translation Memory tab](images/translation-memory.png)

The glossary file and the memory folder are remembered for next time.
