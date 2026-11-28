# wnb2026-Reif-Helmik

#Zespół:
- Karol Reif
- Igor Hełmik

---

# Potok bioinformatyczny DArTseq → VCF w Snakemake

## 1. Opis zadania
Celem projektu jest zbudowanie w pełni automatycznego, powtarzalnego potoku bioinformatycznego przekształcającego surowe dane genotypowania redukcyjnego **DArTseq** do standardowego formatu **VCF** przy użyciu menedżera przepływu pracy **Snakemake** oraz środowisk **Conda**.

Plik wejściowy z platformy DArT zawiera krótkie sekwencje sond oraz warianty SNP zapisane w układzie dwuwierszowym bez odniesienia do aktualnego genomu referencyjnego. Nasz potok mapuje sondy do genomu programem **BLAST (`blastn`)**, przelicza pozycję SNP na współrzędne genomowe z uwzględnieniem orientacji nici (`+` / `-`), uzgadnia allele `REF` i `ALT` dla nici odwrotnej (reverse complement), konwertuje genotypy DArT do formatu VCF (`0/0`, `0/1`, `1/1`, `./.`), waliduje wynik i filtruje markery pod kątem jakości.

**Autorzy:** Karol Reif, Igor Hełmik

---

## 2. Dane wejściowe
* **Macierz DArTseq:** `data/dart/DArT_SNP.csv` — plik CSV zawierający metadane w wierszach 1–4, nagłówek kolumn w wierszu 5 oraz dane dla **2008 markerów** (4016 wierszy danych w parach `REF`/`SNP`) dla **94 prób** (kolumny 26–119). Plik udostępniony do projektu.
* **Genom referencyjny:** `data/ref/genome.fa` — łubin wąskolistny (*Lupinus angustifolius* L., odmiana **Tanjil**, złożenie **LupAngTanjil_v1.0** / GenBank **`GCA_001865875.1`**, 20 chromosomów `CM007361.1`–`CM007380.1` oraz 13 553 scaffoldy).
* **Pobranie genomu i przygotowanie katalogów (zgodnie ze skryptem z Bloku 3):**

```bash
# 1. Utworzenie katalogów i pobranie genomu z NCBI przy użyciu pakietu entrez-direct (jak w skrypcie get_genome.sh z Bloku 3):
mkdir -p data/dart data/ref
esearch -db assembly -query "GCA_001865875.1" \
  | efetch -format docsum \
  | xtract -pattern DocumentSummary -element FtpPath_GenBank \
  | xargs -n 1 sh -c 'wget "$0"/*_genomic.fna.gz'

# 2. Rozpakowanie i umieszczenie pliku w katalogu projektu (zgodnie z pkt 5 Bloku 3):
gunzip -c GCA_001865875.1*_genomic.fna.gz > data/ref/genome.fa
```
*(Alternatywnie można użyć gotowego skryptu `../blok3/get_genome.sh` z plikiem `bio_ids.txt` przygotowanym w ramach Bloku 3).*

---

## 3. Uruchomienie i czas działania

### Wymagania i obsługiwane systemy
Potok jest niezależny od sprzętu i można go uruchomić na dowolnym systemie operacyjnym obsługującym narzędzia uniksowe oraz Conda/Mamba:
* **Linux** (lokalnie lub na klastrze obliczeniowym, np. `bem2` w WCSS),
* **macOS** (natywnie w Terminalu lub w kontenerze Docker),
* **Windows** (poprzez WSL2, maszynę wirtualną Vagrant/VirtualBox lub Docker).

**Wymagane oprogramowanie:** Snakemake, Conda/Mamba (środowiska `workflow/envs/blast.yaml` i `workflow/envs/vcf.yaml`) oraz Graphviz (`dot`).

### Instrukcja krok po kroku (od sklonowania do gotowych plików VCF)

```bash
# 1. Klonowanie repozytorium
git clone https://github.com/KarolReif/wnb2026-Reif-Helmik.git
cd wnb2026-Reif-Helmik/projekt

# 2. Umieszczenie plików wejściowych w katalogu data/
# data/dart/DArT_SNP.csv oraz data/ref/genome.fa

# 3. Uruchomienie potoku (4 wątki)
conda activate snakemake-env
snakemake --use-conda -c 4
```

*(Na klastrze `bem2`, przy gotowych środowiskach `blast-env` i `vcf-env`, potok można uruchomić bezpośrednio poleceniem:)*
```bash
PATH="$HOME/.conda/envs/blast-env/bin:$HOME/.conda/envs/vcf-env/bin:$PATH" snakemake -c 4
```

### Przybliżony czas wykonania (4 wątki na klastrze `bem2`)
* Budowa środowisk Conda (tylko za pierwszym razem przy `--use-conda`): **~3–5 min**.
* Pełne przeliczenie danych (indeksowanie genomu + `blastn` dla 2008 sond + generowanie `final.vcf` + walidacja + filtracja jakości): **ok. 20–25 sekund**.

---

## 4. Schemat potoku (`snakemake --rulegraph`)

Graf zależności między regułami potoku wygenerowano poleceniem `snakemake --rulegraph | dot -Tpng > raport/reguly.png`:

![Schemat potoku Snakemake](raport/reguly.png)

---

## 5. Liczby na kolejnych etapach potoku

Zestawienie wygenerowane automatycznie w plikach `raport/statystyki.md` oraz `raport/jakosc_dart.md`:

| Etap potoku | Liczba |
|---|---:|
| Sondy wejściowe (`probes.fa`) | 2008 |
| Sondy z trafieniem BLAST (`evalue <= 1e-10`) | 1984 |
| Trafienia po filtrze (`pident >= 96%`, `length >= 68 pz`) | 1543 |
| Wybrane najlepsze dopasowania | 1543 |
| Orientacja nici (`+` / `-`) | 810 / 733 |
| Ostateczne warianty w `final.vcf` | 1543 |
| Warianty po filtrze jakości DArT (`final_jakosc.vcf`) | 1160 |

---

## 6. Wyniki walidacji

Szczegółowy raport znajduje się w pliku `raport/walidacja.md`:
* **Poprawność składni (`bcftools view`):** status **`OK`** (pełna zgodność ze specyfikacją `VCFv4.2`).
* **Spójność pliku:** `4` linie nagłówkowe `##`, `0` duplikatów identyfikatorów markerów (`ID`), dokładnie **`103` kolumny** w każdym wierszu danych (`9` standardowych kolumn VCF + `94` próby).
* **Zgodność alleli z genomem referencyjnym (`samtools faidx`):** `genom = DArT REF` dla **367** wariantów, `genom = DArT ALT` dla **338** wariantów, poza `{REF, ALT}` dla **838** wariantów — łącznie **`45.7%`** spójności. Pozostałe różnice wynikają z odmienności genetycznej badanych linii od odmiany referencyjnej *Tanjil*, a drobne insercje lub delecje wewnątrz sondy potrafią przesunąć wyliczoną pozycję SNP o 1–2 zasady.

---

## 7. Rozszerzenie własne (filtrowanie po jakości markera DArT)
* **Co zrobiliśmy (Rozszerzenie nr 3, Issue #21):** Dodaliśmy regułę `filtruj_jakosc_dart`, która odczytuje metryki jakościowe bezpośrednio z surowego pliku `DArT_SNP.csv` i filtruje wynikowy `final.vcf` według progów zdefiniowanych w `config/config.yaml` (`min_call_rate: 0.90`, `min_rep_avg: 95`). Wynik trafia do `results/04_vcf/final_jakosc.vcf` oraz `raport/jakosc_dart.md`.
* **Po co i co z tego wynika:** Samo dopasowanie sondy przez BLAST potwierdza jedynie jej położenie w genomie, ale nie gwarantuje wiarygodnych genotypów we wszystkich 94 próbach. Markery z niskim wskaźnikiem wywołania (`CallrateREF`) mają dużo braków danych (`./.`), a niska powtarzalność techniczna (`Reproducibility`) zwiększa ryzyko błędów genotypowania. Odfiltrowanie słabszych markerów odrzuciło **383** warianty niskiej jakości i pozostawiło **1160** z `1543` wariantów (**`75.2%`**), co podnosi wiarygodność danych do dalszych analiz populacyjnych.

---

## 8. Decyzje analityczne i uzasadnienie

1. **Progi filtrowania BLAST (`min_pident: 96.0`, `min_aln_len: 68`, `blast_evalue: 1e-10`):**
   Sondy DArT mają ok. **69 nukleotydów** długości i każda z nich ma w środku badany wariant SNP — przez tę jedną różnicę identyczność z genomem już na starcie spada do ok. `98.5%`. Ustawienie progu na `96%` pozwala na 2–3 różnice (sam SNP oraz 1–2 dodatkowe różnice między naszymi roślinami a odmianą referencyjną *Tanjil*), a jednocześnie odrzuca przypadkowe dopasowania do podobnych, powtórzonych fragmentów DNA. Minimalna długość dopasowania `68 pz` pilnuje, żeby dopasowała się niemal cała sonda — gdyby dopasowanie urwało się wcześniej, pozycja SNP mogłaby zostać źle wyliczona.

2. **Wielokrotne mapowania (`blast_max_target_seqs: 1` i wybór po `bitscore`):**
   Jeśli jedna sonda pasuje w kilka miejsc genomu, sortujemy wyniki po punktacji `bitscore` od najlepszego i bierzemy tylko pierwsze trafienie (`sort -k1,1 -k12,12gr | awk '!widziane[$1]++'`). Dzięki temu zachowujemy więcej markerów (`1543`) i nie mamy duplikatów w pliku VCF. Trzeba jednak pamiętać o ograniczeniu: jeśli dwa miejsca w genomie mają identyczny wynik `bitscore`, wybór pierwszego z nich jest losowy — przy budowaniu precyzyjnych map genetycznych bezpieczniej byłoby całkowicie wyrzucać takie niejednoznaczne sondy.

3. **Zostawienie nieprzypisanych scaffoldów (`CHROM`):**
   W pliku VCF zostawiliśmy wszystkie dopasowania z genomu — zarówno te na 20 głównych chromosomach (`CM007361.1`–`CM007380.1`), jak i na mniejszych, nieprzypisanych jeszcze do chromosomów fragmentach (scaffoldach). Warianty na scaffoldach nadal pokazują prawdziwe różnice genetyczne między osobnikami (przydają się np. do badania pokrewieństwa czy analizy PCA), a jeśli w dalszej analizie będą przeszkadzać, można je łatwo odfiltrować po nazwie w kolumnie `#CHROM`.

4. **Zamiana zapisu DArT na genotypy diploidalne (`0/0`, `0/1`, `1/1`, `./.`):**
   W pliku DArT każdy marker to dwa wiersze (`REF` i `SNP`), gdzie `1` oznacza obecność danego wariantu, `0` jego brak, a `-` brak odczytu. Łączymy te pary w standardowy zapis dla organizmów diploidalnych: `(1,0) -> 0/0` (homozygota referencyjna), `(1,1) -> 0/1` (heterozygota), `(0,1) -> 1/1` (homozygota alternatywna), a każdy brak `-` zapisujemy jako `./.`. Dodatkowo, jeśli sonda dopasowała się do nici odwrotnej (`-`), odwracamy litery alleli na przeciwne (`A↔T`, `C↔G`), żeby zgadzały się z nicią główną genomu referencyjnego.

---

## 9. Podział pracy w zespole

### Karol Reif (`KarolReif`)
* **Etap 3 (Issue #15):** filtrowanie wyników BLAST, wybór najlepszego dopasowania i ustalenie orientacji nici (`+` / `-`).
* **Etap 4 (Issue #16):** obliczenie współrzędnych genomowych wariantów SNP.
* **Etap 5 (Issue #17):** zmiana alleli referencyjnych i alternatywnych dla nici ujemnej (`korekta_alleli_minus`).
* **Rozszerzenie własne (Issue #21):** wdrożenie filtrowania po jakości markera DArT (`filtruj_jakosc_dart`), generowanie grafu reguł oraz dokumentacja `README.md`.

### Igor Hełmik (`ihelmik77`)
* **Konfiguracja i Etapy 1–2:** przygotowanie struktury repozytorium, pliku `config.yaml`, środowisk Conda (`envs/blast.yaml`, `envs/vcf.yaml`), ekstrakcja danych z CSV (`extract_probes`, `extract_snp_info`) oraz budowa bazy i mapowanie BLAST (`makeblastdb`, `blastn`).
* **Etap 6 (Issue #18):** przekształcenie dwuwierszowej macierzy DArT do formatu genotypów VCF (`workflow/scripts/genotypy.awk`).
* **Etap 7 (Issue #19):** złączenie danych, sortowanie i wygenerowanie pliku `final.vcf`.
* **Etap 8 (Issue #20):** automatyczna walidacja wyników (`bcftools`, `samtools faidx`) oraz raporty liczbowe z każdego etapu (`statystyki.md`, `walidacja.md`).
* **Rozszerzenie własne (Issue #21):** wdrożenie filtrowania po jakości markera DArT (`filtruj_jakosc_dart`).
