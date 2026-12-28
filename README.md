# Mluvící kytky

🇨🇿 [Česky](#česky) · 🇬🇧 [English](#english)

# Česky

Kytky, které si řeknou o vodu, poděkují a postěžují si na počasí. Mluví přes hlasového asistenta a hlášky si můžeš přepsat.

## Co umí

- **Žízeň:** když některá vyschne, poprosí o zalití
- **Poděkování:** po zalití poděkují
- **Šedivý den:** když je zataženo, rozsvítí si světla, okomentují to a po čase zhasnou

Mluví, jen když jsi doma. Žízeň a poděkování taky jen v hodinách, které nastavíš.

## Instalace

Ťukni na tlačítko, potvrď import a z šablony vytvoř automatizaci:

**Kytky hlásí žízeň**

[![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Ftomaszbrna%2Fha-mluvici-kytky%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Ftomaszbrna%2Fkytky-zizen.yaml)

**Kytky děkují za zalití**

[![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Ftomaszbrna%2Fha-mluvici-kytky%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Ftomaszbrna%2Fkytky-podekovani.yaml)

**Šedivý den pro kytky**

[![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Ftomaszbrna%2Fha-mluvici-kytky%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Ftomaszbrna%2Fkytky-sedivy-den.yaml)

Nebo v HA otevři **Nastavení → Automatizace a scény → Šablony → Importovat šablonu** a vlož adresu souboru ze složky [`blueprints`](blueprints).

## Nastavení

Na žízeň a poděkování potřebuješ čidlo vlhkosti půdy. Hranice si nastav podle svých kytek, každé čidlo měří trochu jinak. Vyber jen tu šablonu, která se ti hodí, na sobě nezávisejí.

Napsáno pro Home Assistant 2026.12, na starších verzích nevyzkoušeno.

## Licence

MIT. Vzniklo pro osobní použití s pomocí AI (Claude).

# English

**Talking plants.** Plants that ask for water, say thank you and complain about the weather. They speak through your voice assistant.

## Features

- **Thirsty:** asks for water when a plant dries out
- **Grateful:** says thank you after watering
- **Grey day:** turns on the grow lights when it is cloudy, comments on it and turns them off later

They speak only when you are at home. The first two also only within the hours you set.

The default lines are in Czech. Replace them with your own, one per row, for example:

```
Your plants here. We are thirsty, please water us.
Hello, it is getting dry in here. A drink would be lovely.
```

## Installation

Click the button, confirm the import and create an automation from the blueprint:

**Thirsty plants**

[![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Ftomaszbrna%2Fha-mluvici-kytky%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Ftomaszbrna%2Fkytky-zizen.yaml)

**Grateful plants**

[![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Ftomaszbrna%2Fha-mluvici-kytky%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Ftomaszbrna%2Fkytky-podekovani.yaml)

**Grey day for plants**

[![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Ftomaszbrna%2Fha-mluvici-kytky%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Ftomaszbrna%2Fkytky-sedivy-den.yaml)

Or open **Settings → Automations & scenes → Blueprints → Import blueprint** and paste the address of the file from [`blueprints`](blueprints).

## Setup

The first two need a soil moisture sensor. Set the limits to suit your plants, as every sensor measures a little differently. Use only the blueprints you like; they do not depend on each other.

Written for Home Assistant 2026.12, not tested on older versions.

## Licence

MIT. Made for personal use with the help of AI (Claude).
