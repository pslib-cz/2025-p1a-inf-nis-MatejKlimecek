# Katalog požadavků – IS BlendHub

## 1. Funkční požadavky (F)

### Webová platforma
* **F-01: Registrace a přihlášení** – Tvorba uživatelského účtu, správa profilu, zabezpečené přihlašování.
* **F-02: Správa repozitářů** – Založení (veřejný/soukromý), přejmenování, archivace a smazání projektu.
* **F-03: Správa přístupových práv** – Přidělování rolí v týmu (Prohlížeč, Přispěvatel, Správce).
* **F-04: Forkování** – Kopírování povolených veřejných projektů do vlastního profilu uživatele.
* **F-05: Historie změn** – Přehled provedených commitů, autorů a časových značek na webu.

### Blender Add-on
* **F-06: Autentizace** – Přihlášení doplňku k serveru pomocí vygenerovaného API klíče (tokenu).
* **F-07: Inicializace projektu** – Stáhnutí (klonování) repozitáře z webu nebo lokální založení projektu.
* **F-08: Operace PUSH** – Uložení scény a odeslání `.blend` souboru na server s popisem změn.
* **F-09: Operace PULL** – Kontrola novějších verzí na serveru a stažení aktualizací do Blenderu.
* **F-10: Detekce a řešení konfliktů** – Pokud je na serveru novější verze, systém zabrání přepsání a nabídne automatické větvení ve formátu `[větev]-[uživatel]-[čas]`.
* **F-11: Správa a přejmenování větví** – Možnost přepínat se mezi verzemi v Blenderu a dodatečně přejmenovat automatický název větve.
* **F-12: Automatické balení assetů** – Add-on před odesláním automaticky zapne „pack resources“ (vloží textury do `.blend`), aby se neztratila externí data.

### Serverová část (Core)
* **F-13: Extrakce assetů** – Server po přijetí `.blend` souboru rozbalí textury pro další zpracování.
* **F-14: Deduplikace dat** – Server porovnává hashe textur. Identické soubory ukládá pouze jednou, novější verze projektu na ně pouze odkazují (úspora místa).

---

## 2. Nefunkční požadavky (NF)

* **NF-01: Asynchronní přenos** – Síťové operace (push/pull) v Blenderu musí běžet na pozadí, aby nezamrzalo uživatelské rozhraní.
* **NF-02: Kompatibilita** – Add-on musí fungovat v Blenderu verze 3.6 LTS až po nejnovější stabilní verze (Python 3).
* **NF-03: Bezpečnost dat** – Šifrování komunikace přes HTTPS, striktní kontrola přístupových práv k soukromým datům.
* **NF-04: Výkon úložiště** – Architektura serveru optimalizovaná pro rychlý přenos a ukládání velkých binárních souborů (stovky MB).
