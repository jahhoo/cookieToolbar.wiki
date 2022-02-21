**Vzorový konfigurační soubor JSON**


```json

{
  "company": "Instituce",
  "defaultLang": "cs",
  "allowSaveDisableCookie": true,
  "configCookieName": "CookieSettings",
  "styles": {
    "bg": "lightblue",
    "color": "black",
    "maxWidth": 800,
    "align": "center"
  },
  "labels": {
    "cs": {
      "toolbarTitle": "Souhlas s používáním Cookies",
      "toolbarText": "Soubory cookie používáme ke zlepšení našich webových stránek, možnosti personifikace stránek a hlavně abychom Vám poskytli komfort při používání těchto stránek.",
      "advanced": "Podrobné nastavení",
      "confirm": "Přijmout vše",
      "cancel": "Odmítnout",
      "save": "Uložit",
      "enableAll": "Povolit vše",
      "domain": "Doména",
      "expire": "Platnost",
      "description": "Popis",
      "controller": "Zpracovatel",
      "necessary": "Nezbytné Cookies",
      "necessary_description": "Tyto Cookie jsou nezbytené pro zobrazení této webové stránky. Ukládá se zde i souhlas ohledně nastavení Cookie.",
      "analytics": "Analytické Cookies",
      "analytics_description": "Tyto Cookie nám pomámhají vylepšit naše webové stránky shromažďováním a hlášením informací o tom, jak je používáte. Tento způsob přímo nikoho neidentifikuje.",
      "personalization": "Personalizační Cookies",
      "personalization_description": "Tyto Cookie jsou důležité pro přizpůsobení stránek vám na míru.",
      "marketing": "Marketingové Cookies",
      "marketing_description": "Tyto Cookie pomáhají správmě zacílit reklamy."
    },
    "en": {
      "toolbarTitle": "Our use of cookies",
      "toolbarText": "We use the necessary cookies to make our site work. We'd also like to set analytics cookies that help us make improvements by measuring how you use the site. These will be set only if you accept.",
      "advanced": "Andvanced options",
      "confirm": "Confirm All",
      "cancel": "Cancel",
      "save": "Save",
      "enableAll": "Enable All",
      "domain": "Domain",
      "expire": "Expire",
      "description": "Description",
      "controller": "Controller",
      "necessary": "Necessary Cookies",
      "necessary_description": "Necessary cookies enable core functionality such as security, network management, and accessibility. You may disable these by changing your browser settings, but this may affect how the website functions.",
      "analytics": "Analytics Cookies",
      "analytics_description": "We'd like to set Google Analytics cookies to help us improve our website by collecting and reporting information on how you use it. The cookies collect information in a way that does not directly identify anyone.",
      "personalization": "Personalization Cookies",
      "personalization_description": "",
      "marketing": "Marketing Cookies",
      "marketing_description": ""
    }
  },
  "necessary": [
    {
      "item": "CookieSettings",
      "controller": "",
      "expire": 365,
      "domain": "",
      "description": {
        "cs": "Ukládá souhlas uživatele s používáním Cookies",
        "en": "Stores the user's consent to the use of cookies"
      }
    },
    {
      "item": "PHPSESID",
      "controller": "",
      "expire": false,
      "domain": "",
      "description": {
        "cs": "Ukládá informace o aktuální relaci",
        "en": "Stores information about the current session"
      }
    }
  ],
  "analytics": [
    {
      "item": "_ga",
      "controller": "Google Inc",
      "expire": 365,
      "domain": "",
      "description": {
        "cs": "Ukládá unikátní ID, které slouží pro generování statistických dat s informacemi o využívání webu ze strany uživatele",
        "en": "Registers a unique ID that is used to generate statistical data on how the visitor uses the web site"
      }
    },
    {
      "item": "_gid",
      "controller": "Google Inc",
      "expire": 1,
      "domain": "",
      "description": {
        "cs": "Ukládá unikátní ID, které slouží pro generování statistických dat s informacemi o využívání webu ze strany uživatele",
        "en": "Registers a unique ID that is used to generate statistical data on how the visitor uses the web site"
      }
    },
    {
      "item": "_gat_*",
      "controller": "Google Inc",
      "expire": 1,
      "domain": "",
      "description": {
        "cs": "Reguluje provoz a předchází problémům v Google Analytics",
        "en": "Used by Google Analytics to throttle request rate"
      }
    }
  ],
  "personalization": [],
  "marketing": []
}


```