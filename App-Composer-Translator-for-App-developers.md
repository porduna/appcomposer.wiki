# App Composer Translator for App developers

If you're an App developer and you want teachers to translate your applications with the App Composer Translator, you must use the [OpenSocial i18n guidelines](https://developers.google.com/gadgets/docs/i18n), and, optionally, you may use the Extensions described below.

By supporting the OpenSocial guidelines, teachers will be able to translate your application automatically [from the App Composer Translator](http://composer.golabz.eu/translator/). If your application is in the [golabz repo](http://www.golabz.eu), then the application will be in the list in the front page of the App Composer Translator. Otherwise, they will be able to add it manually by providing the URL.

Since you're a developer, you might be interested in other internal details. Those are not in this document, but [[here|App-Composer-Translator---technical-details]].

* [Cases](#cases)
  * [Updates](#updates)
* [Extensions](#extensions)
  * [Notifications](#notifications)
  * [Namespaces](#namespaces)
  * [Categories](#categories)
  * [External, not-OpenSocial applications](#external-not-opensocial-applications)
* [Feedback](#feedback)

## Cases

You may provide, in addition to English, more languages. Say that you support both English and German. The following situations will apply:

1. For those languages that you provide, the ILS will NEVER use the App Composer. So if you provide English and German, you will always see what you put in those two files. In general, the App Composer will not enable teachers to translate those pages (see details [below](#updates)).
1. For those languages that you DO NOT provide, the ILS will ALWAYS try to use the App Composer automatically. If a teacher translates the app to Spanish, in few seconds / minutes anyone using your application in Go-Lab will see it with those translations.

Therefore the process is automatic. However, you may download the translations in a wide variety of formats in the [development page](http://composer.golabz.eu/translator/dev/apps), and you can copy them to your server and use them in other contexts.

### Updates

When App developers update their apps, there are usually new messages. And those messages are sometimes not in the translations served in the servers (e.g., you have a translation to Spanish taken from a previous version). So we detect those messages which are missing or which have the same text in English and in that language, and let teachers change it and consider them "taken from default". 

In these cases, we let teachers translate those texts. But, we explain them that these translations will not be automatically available from the ILS. Instead, the App developers must take those translations manually and update them in their files. The way to do this efficiently is by providing a contact e-mail where to get the [translation notifications](#notifications).

## Extensions

We have provided 4 extensions to the OpenSocial i18n mechanism that optimize the process in the context of Go-Lab: [notifications](#notifications), [namespaces](#namespaces), [categories](#categories) and [external applications](#external-not-opensocial-applications).

### Notifications

If you want to know when teachers are translating your application, you should subscribe for notifications. At this moment, we support a simple mechanism for this, but if you want a different mechanism, please contact us.

#### Subscription mechanism

Right now, the mechanism is the following: in the default translation XML (i.e., the XML file with the translations for the "all" or no language), include a `mails` attribute on the `messagebundle` root tag, including a set of e-mails separated by commas. Example:

```xml
<messagebundle mails="john@example.com,jack@example.com">
    <msg name="hello">Hello</msg>
    <msg name="bye">Good bye</msg>
</messagebundle>
```

In a matter of minutes, the App Composer Translator will contact this page and subscribe those e-mail addresses for changes in those applications using that XML file.

#### Frequency of e-mails

The notification process aims to minimize the number of e-mails submitted, while keeping the information fresh. 

1. The notification process will send a single e-mail to each recipient (e.g., one to John and one to Jack) with all the changes that have ocurred in all their subscriptions. So if John is subscribed to 3 apps and suddenly the three are changed, he will only receive one mail for the three of them.
1. The notification process is run every 5 minutes (could be longer than 5 minutes if other tasks are scheduled).
1. The notification process sends an e-mail only when nobody has changed the translation in at least 5 minutes. This means that if somebody is translating an application, and the notification process is run, it will not include that translation. Instead, in the next iteration, if nobody has performed any change (and therefore they have in theory finished), it will be notified.

#### Why not using the author field?

OpenSocial defines the field `author_email` in the OpenSocial gadget definition. However, we didn't want to use it since:

1. We might be using OpenSocial apps from outside the Go-Lab project who would not want to be notified.
1. Some App developers in Go-Lab are using it with default e-mail addresses.

We want people subscribing being aware of the mechanism.

### Namespaces

Sometimes certain texts are shared among different apps by the same developer. The App Composer, by default, helps by storing existing translations, and suggesting them to teachers translating a second time the same text. 

But, by default using the OpenSocial specification, the App Composer can not assume that two texts with a key `editConfiguration.authoringMode` are exactly same. It is also not possible to rely on the server name (e.g., `editConfiguration.authoringMode` from all the translations in the same host mean the same), since there could be different translations stored in a common repo (e.g., http://graasp.eu/resources/) from different authors.

The solution we've implemented is using _namespaces_. This is an example of regular translation:

```xml
<messagebundle>
      <msg name="editConfiguration.authoringMode">Save initial content</msg>
      <msg name="editConfiguration.authoringMode.tooltip">The content of the tool will saved as initial content for the students</msg>
      <msg name="ut_tools_conceptmapper_cancel">Cancel</msg>
</messagebundle>
```

In the AppComposer translator, we also parse the `namespace` attribute, as follows:

```xml
<messagebundle>
      <msg namespace="http://go-lab.gw.utwente.nl/production/#" name="editConfiguration.authoringMode">Save initial content</msg>
      <msg namespace="http://go-lab.gw.utwente.nl/production/#" name="editConfiguration.authoringMode.tooltip">The content of the tool will saved as initial content for the students</msg>
      <msg name="ut_tools_conceptmapper_cancel">Cancel</msg>
</messagebundle>
```

By providing a namespace, the App Composer will consider this translation _global_ to that namespace. This way, if the same key and namespace are found in other applications, the new value will be automatically applied. So if 3 applications contain the two first messages, whoever translates them to a language, the other two will automatically be translated with those terms, even if no translation existed. The rest of the terms, if they were not present, will taken from English and updated accordingly.

#### Mixing namespaces in a single messagebundle

One single application may contain messages from different namespaces. For example, the Smart Gateway always contains certain terms (such as "Access the lab") which are the same for all the applications. While other terms are provided by the Remote Laboratory Management System and common to all the labs (e.g., WebLab-Deusto, iLab Shared Architecture, RemLabNet), and others are specific to the particular laboratory. For this reason, it's not difficult to find situations such as:

```xml
<messagebundle>
  <!-- ... -->
  <msg name="sunIntensity">Sun intensity</msg>
  <msg name="g4l_location" namespace="http://github.com/gateway4labs/#translations">Location</msg>
  <msg name="temperature_with_units_c" namespace="http://www.remlabnet.eu#translate">Temperature t (C)</msg>
</messagebundle>
```

#### Global namespace for a whole messagebundle

If all the texts have a namespace, it can be explicitly mentioned in the messagebundle root tag. Therefore, the following two examples are equivalent:

```xml
<messagebundle namespace="http://foo">
  <msg name="hello">Hello</msg>
  <msg name="bye">Good bye</msg>
</msg>
</messagebundle>
```

```xml
<messagebundle>
  <msg name="hello" namespace="http://foo">Hello</msg>
  <msg name="bye" namespace="http://foo">Good bye</msg>
</msg>
</messagebundle>
```

**Note:** at this moment, we have hardcoded that this happens to all the messages coming from UTwente, as a proof of concept.

### Categories

When downloading translations from the App Composer Translator (in [this page](http://composer.golabz.eu/translator/dev/apps/)), one may want to download a subset of terms (and not the whole file). For example, multiple applications might share some code, and one could be interested in downloading the translations for that particular code (not for the whole application).

For this reason, we support a `category` attribute, which works as follows:

```xml
<messagebundle>
  <msg name="hello" category="library1" namespace="http://foo">Hello</msg>
  <msg name="bye" category="library2" namespace="http://foo">Good bye</msg>
</msg>
</messagebundle>
```

By default, if no category is provided, the namespace is used. But within a single namespace, it is possible can use different categories. For example:

```xml
<messagebundle namespace="http://go-lab.gw.utwente.nl/production/#">
  <msg name="editConfiguration.authoringMode" category="editConfiguration">Save initial content</msg>
  <msg name="loadSave.clear" category="loadSave">Erase content</msg>
</msg>
</messagebundle>
```

**Note:** at this moment, we have hardcoded that this happens to all the messages coming from UTwente, as a proof of concept.

### External not-OpenSocial applications

External, not-OpenSocial applications may benefit from the App Composer Translator. An exemplary scenario is existing embedded Remote Laboratories. These applications are not OpenSocial and therefore one embedded in an ILS there is no way to contact the App Composer. Furthermore, they might be supporting different i18n mechanisms.

So as to support these applications, the AppComposer provides an extension so that in the default messagebundle one can explictly mention that this application will never be automatically translated only by using the App Composer. It still lets teachers to translate the application, and developers will receive the notifications that new translations are available, and they will manually apply these translations.

The way to support this is by providing an `automatic="false"` attribute to the `messagebundle`:

```xml
<messagebundle automatic="false">
    <msg name="hello">Hello!</msg>
</messagebundle>
```

By using this, the App Composer will always show teachers that this application translated to any language is not instantly translated (but it needs the developer to apply the changes).

For this same reason, the App Composer enables App developers to download the translations in a variety of formats, such as in the one used by the [jQuery i18n library](https://github.com/wikimedia/jquery.i18n), a Java .properties file, and the JSON format used in the Smart Gateway. If you need an additional format, contact us to support it.

## Feedback

Please, report any suggestion to [Pablo Orduña](http://morelab.deusto.es/p/pablo-orduna/) and [Luis Rodriguez-Gil](http://morelab.deusto.es/p/luis-rodriguez-gil/).