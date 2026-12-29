# Cricketer Research Analysis

A Claude Code skill that researches any cricketer and produces a source-verified dossier as a formatted PDF, plus the research made with it.

The skill covers men's and women's cricket, any country or era, and international, domestic and franchise careers. Name one player for a profile, or two or more for a head-to-head comparison that ends in a verdict.

## What's in this repository

| Path | Contents |
|---|---|
| `cricketer-research/` | The skill: instructions, source guide, comparison format, PDF builder and test cases |
| `profiles/` | Finished player dossiers, each as Markdown source plus PDF |
| `cricketer-research-workspace/` | Results from the first round of skill testing |

```
cricketer-research/
├── SKILL.md                      instructions Claude follows
├── references/
│   ├── sources.md                which sites hold which facts, and which block automated access
│   └── comparison-format.md      structure for head-to-head comparisons
├── scripts/
│   ├── make_pdf.sh               builds a PDF from a dossier's Markdown
│   └── md_to_pdf.py              the converter it runs
└── evals/                        four test cases with grading checks
```

## What a dossier contains

1. **Identity header:** full name, birth, teams, role, debuts in each format, status, and the date the statistics were checked.
2. **Career statistics:** batting and bowling tables for each format, with first-class, List A and T20 rows where they matter.
3. **Career arc:** the shape of the career, from debut to retirement or current standing.
4. **Angle section:** included when you say what the research is for, such as an article or a scouting report.
5. **Playing style:** technique, strengths and weaknesses, drawn from documented analysis.
6. **Summary table** of role, strengths, weaknesses and legacy.
7. **Attribute ratings out of 10**, each with a one-line reason, drawn as a bar chart in the PDF.
8. **Records and milestones**, each checked for whether it still stands.
9. **Recent form**, or what the player has done since retiring.
10. **Off-field context:** captaincy, sanctions, injuries.
11. **Numbered sources** with links and access dates.

Facts that sources disagree on are shown with both versions and their sources, not settled silently. Figures that cannot be confirmed are marked unconfirmed rather than filled in from memory.

## Install

The skill needs [Claude Code](https://claude.com/claude-code). Link the skill folder into your personal skills directory:

```bash
git clone https://github.com/pneelamr/cricketer-research-analysis.git
ln -s "$(pwd)/cricketer-research-analysis/cricketer-research" ~/.claude/skills/cricketer-research
```

Claude Code picks it up in the next session.

## Use

Ask in plain language. For example:

- `research Rashid Khan`
- `do a full profile on Ellyse Perry, with WBBL stats`
- `compare Virat Kohli and Steve Smith. Who's the better Test batter?`
- `I need a dossier on Sikandar Raza for an article on cricketers who play for a country they weren't born in`

Claude researches the player on the web, writes the dossier to `profiles/<first-last>.md` (comparisons go to `comparisons/<a>-vs-<b>.md`), builds the PDF next to it, and replies with a short summary and the PDF's location.

## Building a PDF by hand

To rebuild a PDF after editing its Markdown:

```bash
bash cricketer-research/scripts/make_pdf.sh profiles/sachin-tendulkar.md
bash cricketer-research/scripts/make_pdf.sh profiles/sachin-tendulkar.md --page-size a4
```

The default page size is US Letter. The script needs the reportlab Python library. It uses the system copy if one is installed; otherwise, on first use, it installs reportlab into a private environment under `~/.cache/cricketer-research`, leaving the system Python untouched.

## Profiles

| Player | Files | Statistics as of |
|---|---|---|
| Sachin Tendulkar | [PDF](profiles/sachin-tendulkar.pdf) · [Markdown](profiles/sachin-tendulkar.md) | Final career figures; records checked 17 November 2026 |
| Rahul Dravid | [PDF](profiles/rahul-dravid.pdf) · [Markdown](profiles/rahul-dravid.md) | Final career figures; records and post-playing roles checked 17 November 2026 |
| Krunal Pandya | [PDF](profiles/krunal-pandya.pdf) · [Markdown](profiles/krunal-pandya.md) | Active player; IPL figures to the end of the 2026 season, List A and T20 to 3 January 2026, checked 25 November 2026 |
| KL Rahul | [PDF](profiles/kl-rahul.pdf) · [Markdown](profiles/kl-rahul.md) | Active player; international and first-class figures to 23 November 2026 (after the first Test in New Zealand), IPL to the end of the 2026 season |
| Virat Kohli | [PDF](profiles/virat-kohli.pdf) · [Markdown](profiles/virat-kohli.md) | Active in ODIs and the IPL; ODI figures to 15 November 2026 (end of the New Zealand series), final Test and T20I figures, IPL to the end of the 2026 season; checked 26 November 2026 |
| Rahul Sharma | [PDF](profiles/rahul-sharma.pdf) · [Markdown](profiles/rahul-sharma.md) | Retired (2022); final career figures, with legends cricket to 2025; checked 26 November 2026 |
| Rohit Sharma | [PDF](profiles/rohit-sharma.pdf) · [Markdown](profiles/rohit-sharma.md) | Active in ODIs and the IPL; ODI figures to 15 November 2026 (end of the New Zealand series), final Test and T20I figures, IPL to the end of the 2026 season; checked 26 November 2026 |
| Suryakumar Yadav | [PDF](profiles/suryakumar-yadav.pdf) · [Markdown](profiles/suryakumar-yadav.md) | Active in domestic and IPL cricket, out of the India side since June 2026; international figures to 8 March 2026, IPL to the end of the 2026 season, domestic to 26 November 2026; checked 26 November 2026 |
| Rishabh Pant | [PDF](profiles/rishabh-pant.pdf) · [Markdown](profiles/rishabh-pant.md) | Active in Tests and the IPL; Test figures to 23 November 2026 (after the first Test in New Zealand), ODI and T20I figures unchanged since August 2024, IPL to the end of the 2026 season; checked 26 November 2026 |
| Ishan Kishan | [PDF](profiles/ishan-kishan.pdf) · [Markdown](profiles/ishan-kishan.md) | Active in all formats; figures to 15 November 2026 (end of the New Zealand ODI series), IPL to the end of the 2026 season; checked 26 November 2026 |
| Hardik Pandya | [PDF](profiles/hardik-pandya.pdf) · [Markdown](profiles/hardik-pandya.md) | Active but injured, no matches since 24 May 2026; figures to that date, international to 8 March 2026; checked 26 November 2026 |
| Ravindra Jadeja | [PDF](profiles/ravindra-jadeja.pdf) · [Markdown](profiles/ravindra-jadeja.md) | Active in Tests, ODIs and the IPL; tables to 18 January 2026 with 2026 Test and ODI matches added in notes, final T20I figures; checked 26 November 2026 |
| Rahul Chahar | [PDF](profiles/rahul-chahar.pdf) · [Markdown](profiles/rahul-chahar.md) | Active in domestic, IPL and county cricket, no India matches since 2021; international, List A and T20 figures to 15 August 2026, IPL to the end of the 2026 season, Syed Mushtaq Ali Trophy to 26 November 2026; checked 26 November 2026 |
| R Ashwin | [PDF](profiles/r-ashwin.pdf) · [Markdown](profiles/r-ashwin.md) | Retired from international cricket (2024) and the IPL (2025), still playing overseas T20 leagues; final international and IPL figures, overseas leagues to September 2026; checked 26 November 2026 |
| Shardul Thakur | [PDF](profiles/shardul-thakur.pdf) · [Markdown](profiles/shardul-thakur.md) | Active for Mumbai and in the IPL, no India matches since July 2025; international figures unchanged since then, domestic and IPL to 26 November 2026; checked 26 November 2026 |
| Varun Chakravarthy | [PDF](profiles/varun-chakravarthy.pdf) · [Markdown](profiles/varun-chakravarthy.md) | Active in all white-ball cricket; international figures to 2 November 2026, IPL to the end of the 2026 season, domestic to 14 November 2026; checked 26 November 2026 |
| Jasprit Bumrah | [PDF](profiles/jasprit-bumrah.pdf) · [Markdown](profiles/jasprit-bumrah.md) | Active in all formats; Test figures to 23 November 2026 (after the first Test in New Zealand), white-ball and first-class to 6 November 2026, IPL to the end of the 2026 season; checked 26 November 2026 |
| Bhuvneshwar Kumar | [PDF](profiles/bhuvneshwar-kumar.pdf) · [Markdown](profiles/bhuvneshwar-kumar.md) | Active in T20Is, domestic cricket and the IPL; T20I figures include the October–November 2026 New Zealand series, no Tests since 2018 or ODIs since 2022, domestic to 24 November 2026; checked 26 November 2026 |
| Mohammed Shami | [PDF](profiles/mohammed-shami.pdf) · [Markdown](profiles/mohammed-shami.md) | Retired from Tests on 6 November 2026, still available for white-ball cricket; final Test figures, ODI and T20I unchanged since March 2025, domestic and IPL to 26 November 2026; checked 26 November 2026 |
| Shreyas Iyer | [PDF](profiles/shreyas-iyer.pdf) · [Markdown](profiles/shreyas-iyer.md) | Active, India T20I captain since June 2026; figures to 15 November 2026 (end of the New Zealand ODI series), IPL to the end of the 2026 season; checked 26 November 2026 |
| Deepak Chahar | [PDF](profiles/deepak-chahar.pdf) · [Markdown](profiles/deepak-chahar.md) | Active for Rajasthan, released by Mumbai Indians for IPL 2027, no India matches since 2023; international figures final to date, domestic and IPL to 26 November 2026; checked 26 November 2026 |
| Axar Patel | [PDF](profiles/axar-patel.pdf) · [Markdown](profiles/axar-patel.md) | Active in all formats, India T20I vice-captain; figures to 15 November 2026 (end of the New Zealand ODI series), IPL to the end of the 2026 season; checked 26 November 2026 |
| Kapil Dev | [PDF](profiles/kapil-dev.pdf) · [Markdown](profiles/kapil-dev.md) | Retired (1994); final career figures; checked 27 November 2026 |
| Mohinder Amarnath | [PDF](profiles/mohinder-amarnath.pdf) · [Markdown](profiles/mohinder-amarnath.md) | Retired (last international 1989); final career figures; checked 27 November 2026 |
| Sunil Gavaskar | [PDF](profiles/sunil-gavaskar.pdf) · [Markdown](profiles/sunil-gavaskar.md) | Retired (1987); final career figures; checked 27 November 2026 |
| Kris Srikkanth | [PDF](profiles/kris-srikkanth.pdf) · [Markdown](profiles/kris-srikkanth.md) | Retired (last international 1992); final career figures; checked 27 November 2026 |
| Yashpal Sharma | [PDF](profiles/yashpal-sharma.pdf) · [Markdown](profiles/yashpal-sharma.md) | Died 2021 (last international 1985); final career figures; checked 27 November 2026 |
| Sandeep Patil | [PDF](profiles/sandeep-patil.pdf) · [Markdown](profiles/sandeep-patil.md) | Retired (last international 1986); final career figures; checked 27 November 2026 |
| Kirti Azad | [PDF](profiles/kirti-azad.pdf) · [Markdown](profiles/kirti-azad.md) | Retired (last international 1986), now a Lok Sabha MP; final career figures, political career to June 2026; checked 27 November 2026 |
| Roger Binny | [PDF](profiles/roger-binny.pdf) · [Markdown](profiles/roger-binny.md) | Retired (last international 1987); final career figures; checked 27 November 2026 |
| Madan Lal | [PDF](profiles/madan-lal.pdf) · [Markdown](profiles/madan-lal.md) | Retired (last international 1987); final career figures; checked 27 November 2026 |
| Syed Kirmani | [PDF](profiles/syed-kirmani.pdf) · [Markdown](profiles/syed-kirmani.md) | Retired (last international 1986); final career figures; checked 27 November 2026 |
| Balwinder Sandhu | [PDF](profiles/balwinder-sandhu.pdf) · [Markdown](profiles/balwinder-sandhu.md) | Retired (last international 1984); final career figures; checked 27 November 2026 |
| Ravi Shastri | [PDF](profiles/ravi-shastri.pdf) · [Markdown](profiles/ravi-shastri.md) | Retired (last international 1992); final career figures; checked 27 November 2026 |
| Dilip Vengsarkar | [PDF](profiles/dilip-vengsarkar.pdf) · [Markdown](profiles/dilip-vengsarkar.md) | Retired (last international 1992); final career figures; checked 27 November 2026 |
| Sunil Valson | [PDF](profiles/sunil-valson.pdf) · [Markdown](profiles/sunil-valson.md) | Never capped; first-class career 1977–1988, final figures; checked 27 November 2026 |
| Mohammad Azharuddin | [PDF](profiles/mohammad-azharuddin.pdf) · [Markdown](profiles/mohammad-azharuddin.md) | Retired (last international 2000), now a Telangana minister; final career figures, political career to April 2026; checked 2 December 2026 |
| Subroto Banerjee | [PDF](profiles/subroto-banerjee.pdf) · [Markdown](profiles/subroto-banerjee.md) | Retired (last international 1992); final career figures, national selector until September 2025; checked 2 December 2026 |
| Ajay Jadeja | [PDF](profiles/ajay-jadeja.pdf) · [Markdown](profiles/ajay-jadeja.md) | Retired (last international 2000); final career figures; checked 2 December 2026 |
| Vinod Kambli | [PDF](profiles/vinod-kambli.pdf) · [Markdown](profiles/vinod-kambli.md) | Retired (last international 2000); final career figures, health reports to September 2026; checked 2 December 2026 |
| Sanjay Manjrekar | [PDF](profiles/sanjay-manjrekar.pdf) · [Markdown](profiles/sanjay-manjrekar.md) | Retired (last international 1996), now a broadcaster; final career figures; checked 2 December 2026 |
| Kiran More | [PDF](profiles/kiran-more.pdf) · [Markdown](profiles/kiran-more.md) | Retired (last international 1993); final career figures from Wikipedia and CricketArchive (no cricketweb.net page); checked 2 December 2026 |
| Manoj Prabhakar | [PDF](profiles/manoj-prabhakar.pdf) · [Markdown](profiles/manoj-prabhakar.md) | Retired (last international 1996); final career figures; checked 2 December 2026 |
| Venkatapathy Raju | [PDF](profiles/venkatapathy-raju.pdf) · [Markdown](profiles/venkatapathy-raju.md) | Retired (last international 2001); final career figures; checked 2 December 2026 |
| Javagal Srinath | [PDF](profiles/javagal-srinath.pdf) · [Markdown](profiles/javagal-srinath.md) | Retired (2003), ICC elite-panel match referee; final career figures, refereeing to November 2026; checked 2 December 2026 |
| Pravin Amre | [PDF](profiles/pravin-amre.pdf) · [Markdown](profiles/pravin-amre.md) | Retired (last international 1994); final career figures; checked 2 December 2026 |
| Aashish Kapoor | [PDF](profiles/aashish-kapoor.pdf) · [Markdown](profiles/aashish-kapoor.md) | Retired (last international 2000); final career figures; checked 2 December 2026 |
| Anil Kumble | [PDF](profiles/anil-kumble.pdf) · [Markdown](profiles/anil-kumble.md) | Retired (2008); final career figures, all-time wicket ranking checked 2 December 2026 |
| Nayan Mongia | [PDF](profiles/nayan-mongia.pdf) · [Markdown](profiles/nayan-mongia.md) | Retired (last international 2001); final career figures; checked 2 December 2026 |
| Venkatesh Prasad | [PDF](profiles/venkatesh-prasad.pdf) · [Markdown](profiles/venkatesh-prasad.md) | Retired (last international 2001), Karnataka State Cricket Association president since December 2025; final career figures; checked 2 December 2026 |
| Navjot Sidhu | [PDF](profiles/navjot-sidhu.pdf) · [Markdown](profiles/navjot-sidhu.md) | Retired (last international 1999); final career figures, politics and broadcasting to 2025; checked 2 December 2026 |
| Salil Ankola | [PDF](profiles/salil-ankola.pdf) · [Markdown](profiles/salil-ankola.md) | Retired (1997); final career figures, national selector until 2024; checked 2 December 2026 |
| Sourav Ganguly | [PDF](profiles/sourav-ganguly.pdf) · [Markdown](profiles/sourav-ganguly.md) | Retired (2008), Delhi Capitals head coach for IPL 2027; final career figures; checked 2 December 2026 |
| Sadagoppan Ramesh | [PDF](profiles/sadagoppan-ramesh.pdf) · [Markdown](profiles/sadagoppan-ramesh.md) | Retired (last international 2001); final career figures; checked 2 December 2026 |
| Robin Singh | [PDF](profiles/robin-singh.pdf) · [Markdown](profiles/robin-singh.md) | Retired (last international 2001); final career figures, coaching career to May 2026; checked 2 December 2026 |
| Ajit Agarkar | [PDF](profiles/ajit-agarkar.pdf) · [Markdown](profiles/ajit-agarkar.md) | Retired (2013), India chief selector July 2023 to October 2026; final career figures; checked 2 December 2026 |
| Nikhil Chopra | [PDF](profiles/nikhil-chopra.pdf) · [Markdown](profiles/nikhil-chopra.md) | Retired (last international 2000); final career figures; checked 2 December 2026 |
| Debasis Mohanty | [PDF](profiles/debasis-mohanty.pdf) · [Markdown](profiles/debasis-mohanty.md) | Retired (last international 2001); final career figures; checked 2 December 2026 |
| Amay Khurasiya | [PDF](profiles/amay-khurasiya.pdf) · [Markdown](profiles/amay-khurasiya.md) | Retired (last international 2001); final career figures, coaching to 2026; checked 2 December 2026 |
| Imran Khan | [PDF](profiles/imran-khan.pdf) · [Markdown](profiles/imran-khan.md) | Retired (1992), prime minister 2018–2022, held in Adiala Jail since August 2023; final career figures, politics to August 2026; checked 3 December 2026 |
| Asif Iqbal | [PDF](profiles/asif-iqbal.pdf) · [Markdown](profiles/asif-iqbal.md) | Retired (last international 1980); final career figures; checked 3 December 2026 |
| Asif Masood | [PDF](profiles/asif-masood.pdf) · [Markdown](profiles/asif-masood.md) | Retired (last international 1977); final career figures; checked 3 December 2026 |
| Naseer Malik | [PDF](profiles/naseer-malik.pdf) · [Markdown](profiles/naseer-malik.md) | Died 1999 (last international 1975); final career figures; checked 3 December 2026 |
| Pervez Mir | [PDF](profiles/pervez-mir.pdf) · [Markdown](profiles/pervez-mir.md) | Retired (last international 1977), now a broadcaster; final career figures; checked 3 December 2026 |
| Majid Khan | [PDF](profiles/majid-khan.pdf) · [Markdown](profiles/majid-khan.md) | Retired (last international 1983); final career figures; checked 3 December 2026 |
| Mushtaq Mohammad | [PDF](profiles/mushtaq-mohammad.pdf) · [Markdown](profiles/mushtaq-mohammad.md) | Retired (last international 1979); final career figures; checked 3 December 2026 |
| Sadiq Mohammad | [PDF](profiles/sadiq-mohammad.pdf) · [Markdown](profiles/sadiq-mohammad.md) | Retired (last international 1981); final career figures; checked 3 December 2026 |
| Sarfraz Nawaz | [PDF](profiles/sarfraz-nawaz.pdf) · [Markdown](profiles/sarfraz-nawaz.md) | Retired (last international 1984); final career figures; checked 3 December 2026 |
| Shafiq Ahmed | [PDF](profiles/shafiq-ahmed.pdf) · [Markdown](profiles/shafiq-ahmed.md) | Retired (last international 1980); final career figures; checked 3 December 2026 |
| Wasim Bari | [PDF](profiles/wasim-bari.pdf) · [Markdown](profiles/wasim-bari.md) | Retired (last international 1984); final career figures; checked 3 December 2026 |
| Javed Miandad | [PDF](profiles/javed-miandad.pdf) · [Markdown](profiles/javed-miandad.md) | Retired (last international 1996); final career figures; checked 3 December 2026 |
| Zaheer Abbas | [PDF](profiles/zaheer-abbas.pdf) · [Markdown](profiles/zaheer-abbas.md) | Retired (last international 1985), ICC president 2015–16; final career figures; checked 3 December 2026 |
| Wasim Raja | [PDF](profiles/wasim-raja.pdf) · [Markdown](profiles/wasim-raja.md) | Died 2006 (last international 1985); final career figures; checked 3 December 2026 |
| Sikander Bakht | [PDF](profiles/sikander-bakht.pdf) · [Markdown](profiles/sikander-bakht.md) | Retired (last international 1989), now a broadcaster; final career figures; checked 3 December 2026 |
| Mudassar Nazar | [PDF](profiles/mudassar-nazar.pdf) · [Markdown](profiles/mudassar-nazar.md) | Retired (last international 1989); final career figures; checked 3 December 2026 |
| Haroon Rasheed | [PDF](profiles/haroon-rasheed.pdf) · [Markdown](profiles/haroon-rasheed.md) | Retired (last international 1983), chief selector 2015–16 and 2023; final career figures; checked 3 December 2026 |
| Iqbal Qasim | [PDF](profiles/iqbal-qasim.pdf) · [Markdown](profiles/iqbal-qasim.md) | Retired (last international 1988); final career figures; checked 3 December 2026 |
| Hasan Jamil | [PDF](profiles/hasan-jamil.pdf) · [Markdown](profiles/hasan-jamil.md) | Died 2015 (last international 1978); final career figures; checked 3 December 2026 |
| Abdul Qadir | [PDF](profiles/abdul-qadir.pdf) · [Markdown](profiles/abdul-qadir.md) | Died 2019 (last international 1993); final career figures; checked 3 December 2026 |
| Ijaz Faqih | [PDF](profiles/ijaz-faqih.pdf) · [Markdown](profiles/ijaz-faqih.md) | Retired (last international 1988); final career figures; checked 3 December 2026 |
| Mansoor Akhtar | [PDF](profiles/mansoor-akhtar.pdf) · [Markdown](profiles/mansoor-akhtar.md) | Retired (last international 1990); final career figures; checked 3 December 2026 |
| Mohsin Khan | [PDF](profiles/mohsin-khan.pdf) · [Markdown](profiles/mohsin-khan.md) | Retired (last international 1986); final career figures; checked 3 December 2026 |
| Rashid Khan (Pakistan, born 1959) | [PDF](profiles/rashid-khan-pakistan.pdf) · [Markdown](profiles/rashid-khan-pakistan.md) | Retired (last international 1985); final career figures; checked 3 December 2026 |
| Shahid Mahboob | [PDF](profiles/shahid-mahboob.pdf) · [Markdown](profiles/shahid-mahboob.md) | Retired (last international 1984), now a coach; final career figures; checked 3 December 2026 |
| Tahir Naqqash | [PDF](profiles/tahir-naqqash.pdf) · [Markdown](profiles/tahir-naqqash.md) | Retired (last international 1985); final career figures; checked 3 December 2026 |
| Ijaz Ahmed | [PDF](profiles/ijaz-ahmed.pdf) · [Markdown](profiles/ijaz-ahmed.md) | Retired (last international 2001); final career figures; checked 3 December 2026 |
| Manzoor Elahi | [PDF](profiles/manzoor-elahi.pdf) · [Markdown](profiles/manzoor-elahi.md) | Retired (last international 1995); final career figures; checked 3 December 2026 |
| Rameez Raja | [PDF](profiles/rameez-raja.pdf) · [Markdown](profiles/rameez-raja.md) | Retired (last international 1997), PCB chairman 2021–22, now a broadcaster; final career figures; checked 3 December 2026 |
| Saleem Jaffar | [PDF](profiles/saleem-jaffar.pdf) · [Markdown](profiles/saleem-jaffar.md) | Retired (last international 1992); final career figures; checked 3 December 2026 |
| Saleem Malik | [PDF](profiles/saleem-malik.pdf) · [Markdown](profiles/saleem-malik.md) | Banned for life in 2000 (last international 1999); final career figures; checked 3 December 2026 |
| Saleem Yousuf | [PDF](profiles/saleem-yousuf.pdf) · [Markdown](profiles/saleem-yousuf.md) | Retired (last international 1990); final career figures; checked 3 December 2026 |
| Shoaib Mohammad | [PDF](profiles/shoaib-mohammad.pdf) · [Markdown](profiles/shoaib-mohammad.md) | Retired (last international 1995); final career figures; checked 3 December 2026 |
| Tauseef Ahmed | [PDF](profiles/tauseef-ahmed.pdf) · [Markdown](profiles/tauseef-ahmed.md) | Retired (last international 1993); final career figures; checked 3 December 2026 |
| Wasim Akram | [PDF](profiles/wasim-akram.pdf) · [Markdown](profiles/wasim-akram.md) | Retired (2003), now a broadcaster; final career figures; checked 3 December 2026 |
| Aamer Sohail | [PDF](profiles/aamer-sohail.pdf) · [Markdown](profiles/aamer-sohail.md) | Retired (last international 2000); final career figures; checked 3 December 2026 |
| Aaqib Javed | [PDF](profiles/aaqib-javed.pdf) · [Markdown](profiles/aaqib-javed.md) | Retired (last international 1998), PCB Director of High Performance since May 2025; final career figures; checked 3 December 2026 |
| Inzamam-ul-Haq | [PDF](profiles/inzamam-ul-haq.pdf) · [Markdown](profiles/inzamam-ul-haq.md) | Retired (2007), chief selector until October 2023; final career figures from Wikipedia and CricketArchive (no cricketweb.net page); checked 3 December 2026 |
| Iqbal Sikander | [PDF](profiles/iqbal-sikander.pdf) · [Markdown](profiles/iqbal-sikander.md) | Retired (last international 1992); final career figures; checked 3 December 2026 |
| Moin Khan | [PDF](profiles/moin-khan.pdf) · [Markdown](profiles/moin-khan.md) | Retired (2004), Quetta Gladiators head coach for PSL 11; final career figures; checked 3 December 2026 |
| Mushtaq Ahmed | [PDF](profiles/mushtaq-ahmed.pdf) · [Markdown](profiles/mushtaq-ahmed.md) | Retired (2008), Bangladesh spin coach from 2024; final career figures; checked 3 December 2026 |
| Wasim Haider | [PDF](profiles/wasim-haider.pdf) · [Markdown](profiles/wasim-haider.md) | Retired (last international 1992); final career figures; checked 3 December 2026 |
| Zahid Fazal | [PDF](profiles/zahid-fazal.pdf) · [Markdown](profiles/zahid-fazal.md) | Retired (last international 1995); final career figures; checked 3 December 2026 |
| Younis Khan | [PDF](profiles/younis-khan.pdf) · [Markdown](profiles/younis-khan.md) | Retired (last international 2017); final career figures; checked 25 December 2026 |
| Mohammad Yousuf | [PDF](profiles/mohammad-yousuf.pdf) · [Markdown](profiles/mohammad-yousuf.md) | Retired (last international 2010); final career figures; checked 25 December 2026 |
| Shahid Afridi | [PDF](profiles/shahid-afridi.pdf) · [Markdown](profiles/shahid-afridi.md) | Retired (last international 2018); final career figures; checked 25 December 2026 |
| Kamran Akmal | [PDF](profiles/kamran-akmal.pdf) · [Markdown](profiles/kamran-akmal.md) | Retired from all cricket in 2023 (last international 2017); final career figures; checked 25 December 2026 |
| Imran Nazir | [PDF](profiles/imran-nazir.pdf) · [Markdown](profiles/imran-nazir.md) | Retired from international cricket (last international 2012); final career figures; checked 25 December 2026 |
| Mohammad Hafeez | [PDF](profiles/mohammad-hafeez.pdf) · [Markdown](profiles/mohammad-hafeez.md) | Retired (2022; last international 2021); final career figures; checked 25 December 2026 |
| Shoaib Malik | [PDF](profiles/shoaib-malik.pdf) · [Markdown](profiles/shoaib-malik.md) | Retired from international cricket (last international 2021), left the PSL in 2026; final career figures; checked 25 December 2026 |
| Umar Gul | [PDF](profiles/umar-gul.pdf) · [Markdown](profiles/umar-gul.md) | Retired from all cricket (2020); final career figures; checked 25 December 2026 |
| Danish Kaneria | [PDF](profiles/danish-kaneria.pdf) · [Markdown](profiles/danish-kaneria.md) | Banned for life by the ECB in 2012 (last international 2010); final career figures; checked 25 December 2026 |
| Azhar Mahmood | [PDF](profiles/azhar-mahmood.pdf) · [Markdown](profiles/azhar-mahmood.md) | Retired (last international 2007); final career figures; checked 25 December 2026 |
| Mohammad Sami | [PDF](profiles/mohammad-sami.pdf) · [Markdown](profiles/mohammad-sami.md) | No longer playing (last international 2016); final career figures; checked 25 December 2026 |
| Rana Naved-ul-Hasan | [PDF](profiles/rana-naved-ul-hasan.pdf) · [Markdown](profiles/rana-naved-ul-hasan.md) | No longer playing (last international 2010); final career figures; checked 25 December 2026 |
| Iftikhar Anjum | [PDF](profiles/iftikhar-anjum.pdf) · [Markdown](profiles/iftikhar-anjum.md) | No longer playing (last international 2009); final career figures; checked 25 December 2026 |
| Yasir Arafat | [PDF](profiles/yasir-arafat.pdf) · [Markdown](profiles/yasir-arafat.md) | Retired (last international 2012), now a coach; final career figures; checked 25 December 2026 |
| Misbah-ul-Haq | [PDF](profiles/misbah-ul-haq.pdf) · [Markdown](profiles/misbah-ul-haq.md) | Retired (last international 2017); final career figures; checked 25 December 2026 |
| Abdul Razzaq | [PDF](profiles/abdul-razzaq.pdf) · [Markdown](profiles/abdul-razzaq.md) | Retired (last international 2013); final career figures; checked 25 December 2026 |
| Abdur Rehman | [PDF](profiles/abdur-rehman.pdf) · [Markdown](profiles/abdur-rehman.md) | Retired from international cricket (2018; last international 2014); final career figures; checked 25 December 2026 |
| Ahmed Shehzad | [PDF](profiles/ahmed-shehzad.pdf) · [Markdown](profiles/ahmed-shehzad.md) | Out of the Pakistan side since 2019; figures unchanged since his last international; checked 25 December 2026 |
| Asad Shafiq | [PDF](profiles/asad-shafiq.pdf) · [Markdown](profiles/asad-shafiq.md) | Retired from all cricket (2023; last international 2020); final career figures; checked 25 December 2026 |
| Saeed Ajmal | [PDF](profiles/saeed-ajmal.pdf) · [Markdown](profiles/saeed-ajmal.md) | Retired (2017; last international 2015); final career figures; checked 25 December 2026 |
| Shoaib Akhtar | [PDF](profiles/shoaib-akhtar.pdf) · [Markdown](profiles/shoaib-akhtar.md) | Retired (last international 2011); final career figures; checked 25 December 2026 |
| Umar Akmal | [PDF](profiles/umar-akmal.pdf) · [Markdown](profiles/umar-akmal.md) | Out of the Pakistan side since 2019; figures unchanged since his last international; checked 25 December 2026 |
| Wahab Riaz | [PDF](profiles/wahab-riaz.pdf) · [Markdown](profiles/wahab-riaz.md) | Retired from international cricket (2023; last international 2020); final career figures; checked 25 December 2026 |
| Junaid Khan | [PDF](profiles/junaid-khan.pdf) · [Markdown](profiles/junaid-khan.md) | Out of the Pakistan side since 2019, now a coach; final career figures; checked 25 December 2026 |
| Ehsan Adil | [PDF](profiles/ehsan-adil.pdf) · [Markdown](profiles/ehsan-adil.md) | Active, with the United States (last match for Pakistan 2015); figures to 15 February 2026; checked 25 December 2026 |
| Sarfaraz Ahmed | [PDF](profiles/sarfaraz-ahmed.pdf) · [Markdown](profiles/sarfaraz-ahmed.md) | Retired from international cricket on 15 March 2026 (last international 2023); final career figures; checked 25 December 2026 |
| Rahat Ali | [PDF](profiles/rahat-ali.pdf) · [Markdown](profiles/rahat-ali.md) | Out of the Pakistan side since 2018; final international figures; checked 25 December 2026 |
| Mohammad Irfan | [PDF](profiles/mohammad-irfan.pdf) · [Markdown](profiles/mohammad-irfan.md) | Retired from international cricket (2024; last international 2019); final career figures; checked 25 December 2026 |
| Nasir Jamshed | [PDF](profiles/nasir-jamshed.pdf) · [Markdown](profiles/nasir-jamshed.md) | Banned by the PCB for ten years in 2018 (last international 2015); final career figures; checked 25 December 2026 |
| Sohail Khan | [PDF](profiles/sohail-khan.pdf) · [Markdown](profiles/sohail-khan.md) | Retired from international and first-class cricket (2023); final international figures; checked 25 December 2026 |
| Sohaib Maqsood | [PDF](profiles/sohaib-maqsood.pdf) · [Markdown](profiles/sohaib-maqsood.md) | Out of the Pakistan side since 2021; final international figures; checked 25 December 2026 |
| Yasir Shah | [PDF](profiles/yasir-shah.pdf) · [Markdown](profiles/yasir-shah.md) | Out of the Pakistan side since 2022; final international figures; checked 25 December 2026 |
| Haris Sohail | [PDF](profiles/haris-sohail.pdf) · [Markdown](profiles/haris-sohail.md) | Not picked since January 2023; figures unchanged since his last international; checked 25 December 2026 |
| Mohammad Amir | [PDF](profiles/mohammad-amir.pdf) · [Markdown](profiles/mohammad-amir.md) | Retired from international cricket for the second time (December 2024); final career figures; checked 25 December 2026 |
| Imad Wasim | [PDF](profiles/imad-wasim.pdf) · [Markdown](profiles/imad-wasim.md) | Retired from international cricket for the second time (December 2024); final international figures; checked 25 December 2026 |
| Babar Azam | [PDF](profiles/babar-azam.pdf) · [Markdown](profiles/babar-azam.md) | Active, Test captain since July 2026; figures to 18 October 2026; checked 25 December 2026 |
| Fakhar Zaman | [PDF](profiles/fakhar-zaman.pdf) · [Markdown](profiles/fakhar-zaman.md) | Active in white-ball cricket; infobox figures to 8 March 2026, ODI totals to 31 October 2026 from a news report; checked 25 December 2026 |
| Imam-ul-Haq | [PDF](profiles/imam-ul-haq.pdf) · [Markdown](profiles/imam-ul-haq.md) | Active; figures to 31 August 2026, T20I figures unconfirmed; checked 25 December 2026 |
| Shadab Khan | [PDF](profiles/shadab-khan.pdf) · [Markdown](profiles/shadab-khan.md) | Active in white-ball cricket; figures to 25 October 2026; checked 25 December 2026 |
| Hasan Ali | [PDF](profiles/hasan-ali.pdf) · [Markdown](profiles/hasan-ali.md) | Active; figures to 9 July 2026; checked 25 December 2026 |
| Shaheen Afridi | [PDF](profiles/shaheen-afridi.pdf) · [Markdown](profiles/shaheen-afridi.md) | Active, ODI captain since October 2025; figures to 18 October 2026; checked 25 December 2026 |
| Asif Ali | [PDF](profiles/asif-ali.pdf) · [Markdown](profiles/asif-ali.md) | Retired from international cricket (September 2025; last international 2023); final international figures; checked 25 December 2026 |
| Mohammad Hasnain | [PDF](profiles/mohammad-hasnain.pdf) · [Markdown](profiles/mohammad-hasnain.md) | Not picked since February 2025; in the 2019 squad but played no match; figures unchanged since his last international; checked 25 December 2026 |
| Mohammad Rizwan | [PDF](profiles/mohammad-rizwan.pdf) · [Markdown](profiles/mohammad-rizwan.md) | Active in Tests and ODIs; figures to 31 August 2026, T20Is from ESPNcricinfo via search results; checked 25 December 2026 |
| Haris Rauf | [PDF](profiles/haris-rauf.pdf) · [Markdown](profiles/haris-rauf.md) | Active; figures to 1 September 2026, before the October 2026 tri-series; checked 25 December 2026 |
| Iftikhar Ahmed | [PDF](profiles/iftikhar-ahmed.pdf) · [Markdown](profiles/iftikhar-ahmed.md) | Not picked since June 2024; figures unchanged since his last international; checked 25 December 2026 |
| Salman Ali Agha | [PDF](profiles/salman-ali-agha.pdf) · [Markdown](profiles/salman-ali-agha.md) | Active in Tests and ODIs, replaced as T20I captain in October 2026; figures to 21 October 2026; checked 25 December 2026 |
| Usama Mir | [PDF](profiles/usama-mir.pdf) · [Markdown](profiles/usama-mir.md) | Not picked since January 2024, active in leagues; figures to 27 September 2026; checked 25 December 2026 |
| Mohammad Nawaz | [PDF](profiles/mohammad-nawaz.pdf) · [Markdown](profiles/mohammad-nawaz.md) | Active, served an ICC doping suspension in 2026; figures to 8 March 2026, after his last international; checked 25 December 2026 |
| Abdullah Shafique | [PDF](profiles/abdullah-shafique.pdf) · [Markdown](profiles/abdullah-shafique.md) | Active in Tests; figures to 12 September 2026; checked 25 December 2026 |
| Saud Shakeel | [PDF](profiles/saud-shakeel.pdf) · [Markdown](profiles/saud-shakeel.md) | Active, Test vice-captain; figures to 12 September 2026; checked 25 December 2026 |
| Mohammad Wasim Jr | [PDF](profiles/mohammad-wasim-jr.pdf) · [Markdown](profiles/mohammad-wasim-jr.md) | Active; figures to 4 April 2025, missing his matches since; checked 25 December 2026 |

## Testing

The skill was tested on four prompts: a Tendulkar profile, an Ellyse Perry profile including the WBBL, a Kohli and Smith comparison, and a Sikandar Raza dossier for a themed article. Each prompt was run once with the skill and once without it, then graded against fixed checks.

| Test | With skill | Without skill |
|---|---|---|
| Sachin Tendulkar profile | 8 of 8 | 7 of 8 |
| Ellyse Perry, including the WBBL | 8 of 8 | 6 of 8 |
| Kohli vs Smith, better Test batter | 10 of 10 | 6 of 10 |
| Sikandar Raza, themed article | 8 of 8 | 6 of 8 |

The full outputs, grades and benchmark are in `cricketer-research-workspace/iteration-1/`. Open `review.html` there to browse them. The run times and token counts in the benchmark can't be compared between runs, because usage limits interrupted every run several times.

Those test dossiers came from the first version of the skill and have known gaps, listed in the grading files. The skill was revised afterwards: it now handles blocked sources, contested facts and totals that must add up, and adds the angle section. The checks in `cricketer-research/evals/` were tightened at the same time. The revised skill has not yet been re-run against them.

To re-run the tests with the Claude Code CLI, from the skill folder:

```bash
cd cricketer-research
claude plugin eval . --allow-tools Write,Edit,Bash,WebSearch,WebFetch
```

## Known limitations

- **Blocked statistics sites.** ESPNcricinfo, Statsguru, HowSTAT and Cricbuzz refuse automated access. The skill takes figures from Wikipedia, which reproduces ESPNcricinfo's tables with a date, cross-checks them against cricket.com.au and cricketweb.net, and reads the blocked sites through search results.
- **Current players go stale.** An active player's figures change every match. Each dossier states the date its numbers were checked.
- **Non-Latin text.** The PDF cannot lay out Urdu, Hindi or other non-Latin scripts correctly, and prints emoji as a question mark. The skill writes names in English spelling, and the PDF script warns if anything slips through.
- **Research quality depends on what is published.** Older women's and associate-nation records are often incomplete; the dossiers mark those gaps rather than estimate.

The dossiers are compiled by Claude from public sources. Check figures against the cited sources before publishing them.
