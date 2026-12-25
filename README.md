# WLED voor het bed

Bouwt elke nieuwe stabiele WLED-versie voor de ESP32-S3FN4R2 van het bed (4 MB flash in DIO, 2 MB PSRAM).
WLED levert daar zelf geen build voor.

- GitHub Actions kijkt dagelijks of er een nieuwe WLED-release is, bouwt die en zet hem hier als release met dezelfde tag.
- De firmware meldt deze repo als herkomst (`WLED_REPO`). Home Assistant zoekt updates daardoor hier en installeert ze met de gewone updateknop.
- De repo moet openbaar zijn: Home Assistant downloadt zonder in te loggen.
- Wijzig `WLED_RELEASE_NAME` niet: WLED weigert dan de update.
- Na een andere naam of eigenaar van de repo klopt `WLED_REPO` in de firmware niet meer; bouw en installeer dan opnieuw.
- GitHub zet geplande workflows in een openbare repo uit na 60 dagen zonder activiteit. Zet hem dan weer aan bij Actions.
