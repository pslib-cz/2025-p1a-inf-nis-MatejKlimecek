https://pslib-cz.github.io/2025-p1a-inf-nis-MatejKlimecek/

# BlendHub

**BlendHub** je specializovaný informační a verzovací systém inspirovaný platformami GitHub a GitLab, avšak navržený specificky pro potřeby 3D grafiků, studií a vývojářů pracujících v programu **Blender**. Hlavním cílem projektu je vyřešit problematiku správy verzí a spolupráce u `.blend` souborů, kde běžné textové verzovací nástroje selhávají.

Systém přináší efektivní správu projektů a umožňuje plynulou spolupráci více uživatelů na jedné scéně bez rizika vzájemného přepsání rozdělané práce. BlendHub podporuje standardní operace jako bezpečné odesílání změn na vzdálené úložiště (push), stahování aktualizací (pull) a větvení projektů (forkování) pro komunitní rozvoj, pokud to autor originálu povolí.

Klíčovou součástí ekosystému je **vlastní add-on implementovaný přímo do rozhraní Blenderu**. Tento add-on propojuje klientskou aplikaci se serverovým úložištěm, takže uživatelé mohou provádět synchronizaci, commitování a správu verzí v reálném čase, aniž by museli opouštět pracovní prostředí Blenderu nebo používat externí webový prohlížeč.

### Hlavní funkce systému
* **Verzování pro 3D:** Optimalizované ukládání, pushování a pullování velkých binárních souborů.
* **Integrace v Blenderu:** Custom add-on pro kompletní správu repozitáře přímo z pracovního prostředí.
* **Týmová kooperace:** Paralelní práce na projektech, sledování historie úprav a správa přístupových práv.
* **Komunitní sdílení:** Možnost forkování veřejných repozitářů a sdílení open-source 3D assetů.
