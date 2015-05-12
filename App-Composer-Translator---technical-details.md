# Introduction

This wiki page is only for explaining how it internally works. You probably not need to read this if you're an App developer, neither if you're a teacher. But can be useful to keep confidence on what's going on internally or to provide accurate feedback.

# 5-minute cycles

At least every 5 minutes (sometimes before), there is a synchronization process. This process:

* Takes all the translation URLs, and checks for new translations. 
* It updates all the metadata (subscriptions for notifications, existing translations, etc.)
* If there are new messages, they are copied.
* If there is a missing message (e.g., there is one in English and not in any of the translations), it is copied from English.
* Publishes all the translations to a MongoDB database. You may see the current status of the MongoDB [here](http://composer.golabz.eu/translator/dev/mongodb/apps/). The Go-Lab infrastructure uses this MongoDB (there is no connection from Graasp/Shindig to the App Composer, only to this database).
* Can be triggered from [here](http://composer.golabz.eu/translator/dev/sync/). You can use this page to see when was the last update. It is also triggered whenever somebody is translating an application.

# Translation suggestions

The suggestions come from:
* The Microsoft Translator API. We cache in the local database all the requests, so those messages which have already been requested will not be requested. Otherwise, the first request for a translation might take slightly more because of this.
* The Google Translator API. It requires us to perform one query per word to be translated. For this reason, this is never done online. A batch process attempts to translate all the missing terms (if any) every night. So if one application is published on the golabz repo, until the day after there will be fore sure no suggestion by Google Translator for those words (and depending on the quotas, might take even longer).
* Translations by users. Whenever somebody translates a message, we store that and show it. We store it by key (e.g., "edit_config") and by value (e.g., "Edit Config").
* Translations by developers. If an application provides translations in English and German, the German version is also stored as a suggestion.

