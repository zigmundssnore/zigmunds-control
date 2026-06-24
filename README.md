================================================================
  GLEZNU PIEVIENOŠANAS RĪKS — instrukcija
================================================================

Galvenais fails ir uz DARBVIRSMAS:  "Pievienot gleznu.html"
Dubultklikšķis uz tā atver rīku pārlūkā (Chrome vai Edge).


----------------------------------------------------------------
  1. SAGATAVOŠANA — TIKAI VIENU REIZI (GitHub token)
----------------------------------------------------------------

Lai rīks varētu pievienot gleznas tavai lapai, tam vajag "token"
(atslēgu), kas ļauj rakstīt tavā GitHub repozitorijā.

Kā to izveidot:

1) Atver šo saiti (pieslēdzies GitHub, ja prasa):
   https://github.com/settings/tokens?type=beta

2) Spied "Generate new token".

3) Aizpildi:
   • Token name:  zigmunds-gleznas
   • Expiration:  90 days (vai "No expiration", ja negribi atjaunot)
   • Repository access:  izvēlies "Only select repositories"
        → un izvēlies repozitoriju:  zigmundssnore

4) Sadaļā "Permissions" → "Repository permissions":
   • atrodi "Contents"  →  iestati uz  "Read and write"
   (pārējo neaiztiec)

5) Lejā spied "Generate token".

6) Nokopē izveidoto token (sākas ar  github_pat_... ).
   ⚠️ To parāda TIKAI VIENU REIZI — nokopē uzreiz!

7) Atver "Pievienot gleznu.html", atver "⚙️ Iestatījumi",
   ielīmē token laukā "GitHub token".
   Tas tiek saglabāts tikai tavā datorā — vairs nebūs jāievada.


----------------------------------------------------------------
  2. KĀ PIEVIENOT GLEZNU (katru reizi)
----------------------------------------------------------------

1) Dubultklikšķis uz "Pievienot gleznu.html" (darbvirsmā).
2) Ievelc gleznas bildi (var lielu, oriģinālu — rīks pats saspiedīs).
3) Ieraksti izmēru (piem.: 60 x 42), cenu (piem.: 130).
4) Izvēlies tipu (akvarelis uz papīra / eļļa utt.).
5) Atzīmē:
     ☑ Ierāmēta  — ja glezna ir rāmī (liks pie "Ierāmētās gleznas")
     ☑ Jauns     — ja gribi JAUNUMS nozīmīti
6) Spied "Pievienot un publicēt".
7) Pagaidi paziņojumu "✓ Gatavs!".

Pēc ~1 minūtes glezna ir redzama lapā:
   https://zigmundssnore.github.io/zigmundssnore/

Ja uzreiz neredzi — atver lapu privātajā (incognito) cilnē,
jo parastā pārlūks rāda veco versiju no kešatmiņas.


----------------------------------------------------------------
  KAS NOTIEK AR BILDI (automātiski)
----------------------------------------------------------------

No vienas oriģinālās bildes rīks uztaisa:
  • sīktēlu (~500px)   — galerijas režģim (mazs, ātrs)
  • pilno versiju      — kad uzklikšķina gleznu
  • JPG                — lejupielādes pogai
Oriģinālā lielā bilde NEKAD nenonāk lapā — tāpēc lapa paliek ātra.


----------------------------------------------------------------
  PROBLĒMAS?
----------------------------------------------------------------

• "Kļūda: ... 401"  → token nepareizs vai beidzies. Izveido jaunu (1. solis).
• "Kļūda: ... 403/404" → pārbaudi, ka token atļaujas ir "Contents: Read and write"
                          un izvēlēts pareizais repozitorijs.
• Nekas nenotiek → pārbaudi interneta savienojumu.

Rezerves kopija šim rīkam ir šajā pašā mapē:
   "Pievienot gleznu (rezerves kopija).html"
Ja darbvirsmas fails pazūd, vienkārši nokopē šo atpakaļ uz darbvirsmu.
================================================================
