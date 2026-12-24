# Awesome Machine Learning On Soccer
This repo is created to track awesome links, research papers, and open source projects related to **Machine Learning** applied to **Soccer** analytics! This list is inspired by the **[Analytics Handbook](https://github.com/devinpleuler/analytics-handbook)** created by [Devin Pleuler](https://twitter.com/devinpleuler).


---
## Data

- **Match Data** describe results and betting odds
- **Event Data** describe on-ball events
- **Tracking Data** are records of the coordinate position of every player on the field (and usually the ball), many times per second. State-of-the-art systems collect up to 25 samples-per-second. 

### Dataset
- https://github.com/statsbomb/open-data
- https://github.com/metrica-sports/sample-data
- [Soccer match event dataset](https://figshare.com/collections/Soccer_match_event_dataset/4415000/5)
- [Soccer Video and Player Position Dataset](http://home.ifi.uio.no/paalh/dataset/alfheim/)
- [Football (Soccer) Player and Ball Localization](https://haizaha.com/datasets/soccer-player-and-ball-localization)
- [Footalytics Settled Predictions](https://github.com/footalytics/footalytics-data) — public scored AI 1X2 CSV (free, no signup, CC BY 4.0; pre-kickoff picks graded after the match; daily update). Live board: https://footalytics.farvor.com/accuracy
- [NeonOdds Forecast vs results](https://github.com/neonodds-research/forecast-vs-results) - pre-match win/draw/loss probabilities next to final scores for 396 matches in 13 competitions, Nov-Dec 2026 (CSV, CC BY 4.0, [DOI](https://doi.org/10.5281/zenodo.24986504))

### Website
- [Football-Lineups](https://www.football-lineups.com)
- [Football-Data](https://www.football-data.co.uk/data.php)
- [Footalytics](https://footalytics.farvor.com) - AI football match predictions (win/draw/loss probabilities, confidence tiers, team ratings) with a publicly graded accuracy ledger of all past picks
- [NeonOdds track record](https://neonodds.com/track-record) - calibration of pre-match football forecasts: how often outcomes happened in each probability band, misses included

---
## Tools

### Open Source Projects
- [`socceraction`](https://github.com/ML-KULeuven/socceraction)
- [`matplotsoccer`](https://github.com/TomDecroos/matplotsoccer)
- [`statsbombpy`](https://github.com/statsbomb/statsbombpy)
- [`statsbomb-data-parser`](https://github.com/imrankhan17/statsbomb-parser)
- [`ggsoccer`](https://github.com/Torvaney/ggsoccer)
- [`Friends-of-Tracking-Data`](https://github.com/Friends-of-Tracking-Data-FoTD)
- [`pysport`](https://github.com/pysport)
- [`HarvardSoccer`](https://github.com/HarvardSoccer)

### Notebook
- [`Player_Contribution_To_Pitch_Control`](https://colab.research.google.com/drive/13icigik02kigCq9GlkFhp_k0cdZikFv8)
- [soccer_area_of_action](https://github.com/priya-dwivedi/Deep-Learning/tree/master/soccer_area_of_action)
- [soccer_team_prediction](https://github.com/priya-dwivedi/Deep-Learning/tree/master/soccer_team_prediction)

### Tutorial

- [Soccer Analytics Tutorials](https://github.com/devinpleuler/analytics-handbook#soccer-analytics-tutorials)



---
## Research

<!--
- **[A	 Framework	 for	 Tactical	 Analysis	 and	...](http://nessis.org/nessis11/rudd.pdf)** by [Sarah Rudd](https://twitter.com/srudd_ok)
- **[An Extension of the Pythagorean Expectation ...](https://www.soccermetrics.net/wp-content/uploads/2013/08/football-pythagorean-article.pdf)** by [Howard Hamilton](https://twitter.com/soccermetrics)
- **[Large-Scale Analysis of Soccer Matches ...](https://s3-us-west-1.amazonaws.com/disneyresearch/wp-content/uploads/20141211131038/Large-Scale-Analysis-of-Soccer-Matches-using-Spatiotemporal-Tracking-Data-Paper.pdf)** by Alina Bialkowski et. al
- **[Physics-Based	Modeling	of	Pass	Probabilities	in	Soccer](http://www.sloansportsconference.com/wp-content/uploads/2017/02/1621.pdf)** by [Will Spearman](https://twitter.com/the_spearman) et. al.
- **[Data-Driven	Ghosting	using	Deep	Imitation	Learning](http://www.sloansportsconference.com/wp-content/uploads/2017/02/1671-2.pdf)** by [Hoang	M. Le](https://twitter.com/HoangMinhLe),	Peter	Carr,	Yisong	Yue,	and	[Patrick	Lucey](https://twitter.com/patricklucey)
- **[Beyond Expected Goals](http://www.sloansportsconference.com/wp-content/uploads/2018/02/2002.pdf)** by [Spearman](https://twitter.com/the_spearman)
- **[Not All Passes Are Created Equal: ...](https://dl.acm.org/doi/pdf/10.1145/3097983.3098051)** by [Paul Power](https://twitter.com/counterattack9) et. all
- **[Wide Open Spaces: ...](http://www.sloansportsconference.com/wp-content/uploads/2018/03/1003.pdf)** by [Javier Fernandez](https://twitter.com/JaviOnData) and [Luke Bornn](https://twitter.com/LukeBornn)
- **[Decomposing	the	Immeasurable	Sport: ...](http://www.sloansportsconference.com/wp-content/uploads/2019/02/Decomposing-the-Immeasurable-Sport.pdf)** by [Fernandez](https://twitter.com/JaviOnData), [Bornn](https://twitter.com/LukeBornn), and [Dan Cervone](https://twitter.com/dcervone0)
- **[Modelling the Collective Movement of Football Players](http://uu.diva-portal.org/smash/get/diva2:1365788/FULLTEXT01.pdf)** by [Francisco José Peralta Alguacil](https://twitter.com/PeraltaFran23)
-->
- **[Actions Speak Louder than Goals: Valuing Player Actions in Soccer](https://arxiv.org/pdf/1802.07127.pdf)** by [Tom Decroos](https://twitter.com/TomDecroos), [Lotte Branson](https://twitter.com/LotteBransen), [Jan Van Haaren](https://twitter.com/JanVanHaaren), and [Jesse Davis](https://twitter.com/jessejdavis1)
- **[Machine Learning for Soccer Analytics](Machine_Learning_for_Soccer_Analytics)** by Gunjan Kumar
- **[Modelling the Collective Movement of Football Players](http://www.diva-portal.org/smash/record.jsf?pid=diva2%3A1365788&dswid=-6119)** by FJ Peralta Alguacil
- **[Beyond Expected Goals](http://www.sloansportsconference.com/wp-content/uploads/2018/02/2002.pdf)** by William Spearman
- [Towards A New Method to Analyze the Soccer Teams Tactical Behaviour: Measuring the Effective Area of Play](https://www.researchgate.net/publication/233811663_Towards_A_New_Method_to_Analyze_the_Soccer_Teams_Tactical_Behaviour_Measuring_the_Effective_Area_of_Play)
- [Tactics Analysis in Soccer -- An Advanced Approach](https://www.dshs-koeln.de/fileadmin/redaktion/Institute/Kognitions-_und_Sportspielforschung/Publikationen/Paper/Perl_2013_Tactics-analysis-in-soccer.pdf)
- [Big data and tactical analysis in elite soccer: future challenges and opportunities for sports science](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4996805/)
<!--- **[Dynamic Analysis of Team Strategy in Professional Footbal](https://static.capabiliaserver.com/frontend/clients/barca/wp_prod/wp-content/uploads/2020/01/56ce723e-barca-conference-paper-laurie-shaw.pdf)** by [Laurie Shaw](https://twitter.com/EightyFivePoint) and [Mark Glickman](https://twitter.com/glicko)
- **[Ready Player Run: Off-ball run identification and classification](https://static.capabiliaserver.com/frontend/clients/barca/wp_prod/wp-content/uploads/2020/01/40ba07f4-ready-player-run-barcelona.pdf)** by [Sam Gregory](https://twitter.com/GregorydSam)-->

---
## Reading
- **[Best Football Analytics Pieces](https://medium.com/@GregorydSam/best-football-analytics-pieces-e532844b12e)** by [Sam Gregory](https://twitter.com/GregorydSam).

- **[EightyFivePoints](http://eightyfivepoints.blogspot.com/p/about-this-blog.html)** by [Laurie Shaw](https://twitter.com/EightyFivePoint).

- **[Self-Supervised Representations for Tracking Data](https://karun.in/blog/ssr-tracking-data.html)** by [Karun Singh](https://twitter.com/karun1710)
- **[Interactive Passing Networks](https://karun.in/blog/interactive-passing-networks.html)** by [Karun Singh](https://twitter.com/karun1710)
- **[Introducing Expected Threat (xT)](https://karun.in/blog/expected-threat.html)** by [Karun Singh](https://twitter.com/karun1710)
- **[How Technology Helps Measure Soccer Statistics and Tactics](https://medium.com/@sportsengineer/how-technology-helps-measure-soccer-statistics-and-tactics-7c2627c80a6c)** by Julian Chua
- **[differentgame](https://differentgame.wordpress.com/)**
- **[Analyze a Soccer game using Tensorflow Object Detection and OpenCV](https://towardsdatascience.com/analyse-a-soccer-game-using-tensorflow-object-detection-and-opencv-e321c230e8f2)** by Priya Dwivedi
- **[Detecting soccer players and ball with RetinaNet](https://towardsdatascience.com/detecting-soccer-palyers-and-ball-retinantet-2ab5f997ab2)** by Mendrika Ramarlina



<!--
- **[Assessing The	Performance	of Premier League Goalscorers](https://www.optasportspro.com/news-analysis/assessing-the-performance-of-premier-league-goalscorers/)** by [Sam Green](https://twitter.com/aSamGreen)
- **[Counting Across Borders](https://www.optasportspro.com/news-analysis/blog-counting-across-borders/)** by [Ben Torvaney](https://twitter.com/Torvaney)
- **[Defending Your Patch](https://deepxg.com/2016/02/07/defending-your-patch/)** by [Thom Lawrence](https://twitter.com/lemonwatcher)
- **[Pass Footedness in the Premier League](https://statsbomb.com/2019/04/pass-footedness-in-the-premier-league/)** by [James Yorke](https://twitter.com/jair1970)
- **[Messi Walks Better Than Most Players Run](https://fivethirtyeight.com/features/messi-walks-better-than-most-players-run/)** by [Bobby Gardiner](https://twitter.com/BobbyGardiner)
- **[Game of Throw-Ins](https://www.americansocceranalysis.com/home/2018/11/27/game-of-throw-ins)** by [Eliot McKinley](https://twitter.com/etmckinley)
- **[Expected Threat](https://karun.in/blog/expected-threat.html)** by [Karun Singh](https://twitter.com/karun1710)
- **[Passing Out at the Back](https://www.optasportspro.com/news-analysis/blog-passing-out-at-the-back/)** by [Will Gürpinar-Morgan](https://twitter.com/WillTGM)
- **[The 10 Commandments of Football Analytics](https://theathletic.co.uk/1692489/2020/03/23/the-10-commandments-of-football-analytics/)** by [Tom Worville](https://twitter.com/Worville)
- **[Breaking Down Set Pieces ...](https://statsbomb.com/2019/05/breaking-down-set-pieces-picks-packs-stacks-and-more/)** by [Euan Dewar](https://twitter.com/EuanDewar)
- **[Data Based Coaching: ...](https://www.americansocceranalysis.com/home/2020/3/19/data-based-coaching-how-to-incorporate-data-driven-decisions-into-your-coaching-workflow)** by [Kieran Doyle](https://twitter.com/KierDoyle)
- **[Coaches Reward Goalscorers ...](https://www.americansocceranalysis.com/home/2020/3/30/coaches-reward-goalscorers-they-shouldnt)** by [McKinley](https://twitter.com/etmckinley) and [John Muller](https://twitter.com/johnspacemuller)
-->

---
## Videos
- [Soccermatics: how maths explains football](https://youtu.be/Nv7JYtVbzvI) by [David Sumpter](https://twitter.com/Soccermatics)
<!--


- [Self-Supervised Representations for Tracking Data](https://player.vimeo.com/video/398489039)
  > This 2020 OptaPro Forum talk from [Karun Singh](https://twitter.com/karun1710) represents some state-of-the-art research around autoencoders and feature extraction from tactical context.

- [An American Analyst in London](https://www.youtube.com/watch?v=LA9-V6_ZIUg)
  > Fun conversation at SSAC 2019 between StatsBomb CEO [Ted Knutson](https://twitter.com/mixedknuts), Houston Rockets GM [Daryl Morey](https://twitter.com/dmorey), and some other guy.

- [Beyond the Baseline: ...](https://www.youtube.com/watch?v=o9IjocHyBLE)
  >  This classic 2018 OptaPro Forum talk from the effervescent [Marek Kwiatkowski](https://twitter.com/statlurker) is one of my favorites. Suggests a mixed model approach for personalizing certain soccer metrics.

- [Some Things Aren't Shots](https://www.youtube.com/watch?v=5j-Ij5_3Cs8)
  > Great talk from [Thom Lawrence](https://twitter.com/lemonwatcher) at the 2019 StatsBomb Innovation Conference covering approaches to Expected Possession value.

- [Beyond Save Percentage](https://www.youtube.com/watch?v=V9_20e2ut14&t=1s)
  > Probably the smartest stuff I've seen on evaluation of goalkeeper performance, presented by [Derrick Yam](https://twitter.com/YAMiAM9).
  
-->

---
## Books
- [The Numbers Game](https://www.amazon.com/Numbers-Game-Everything-About-Soccer/dp/0143124560) by [Chris Anderson](https://twitter.com/soccerquant) and [David Sally](https://twitter.com/DavidSally6)
- [Football Hackers](https://www.amazon.com/Football-Hackers-Science-Data-Revolution-ebook/dp/B07NQM3YGK) by [Christoph Biermann](https://twitter.com/chbiermann)
- [Soccermatics](https://www.amazon.com/Soccermatics-Mathematical-Adventures-Beautiful-Bloomsbury-ebook/dp/B01AIB7YKE/ref=tmm_kin_swatch_0?_encoding=UTF8&qid=1588827600&sr=8-1) by [David Sumpter](https://twitter.com/Soccermatics)
- [The Expected Goals Philosophy: A Game-Changing Way of Analysing Football](https://www.amazon.com/Expected-Goals-Philosophy-Game-Changing-Analysing/dp/1089883188/ref=sr_1_1?crid=1N3R5BSSGLAUC&dchild=1&keywords=the+expected+goals+philosophy&qid=1589149015&sprefix=the+expected+goal+p%2Caps%2C203&sr=8-1) by James Tippett

---
## Conferences/Workshops
- [2020 SOUNDERS FC SOCCER ANALYTICS CONFERENCE](https://www.soundersfc.com/socceranalytics)
- [StatsBomb Conference](https://statsbomb.com/conference/)
- BARÇA SPORTS ANALYTICS SUMMIT [2020](https://barcainnovationhub.com/event/barca-sports-analytics-summit-2020/) [2019](https://barcainnovationhub.com/event/barca-sports-analytics-summit-2019/) [2018](https://barcainnovationhub.com/event/barca-football-coach-analytics-summit/)
- OptaPro Analytics Forum [2020](https://www.optasportspro.com/event/analytics-forum/)
- [2020 Google Sports Analytics Meetup](https://www.youtube.com/playlist?list=PLN61gcz35HB7enamPi8bG4bFJNsBPYW27)
- MIT SLOAN Sports analytics conference [2020](http://www.sloansportsconference.com)

---
## Credits

- https://github.com/devinpleuler/analytics-handbook
- ["Statistics Meets Soccer" Reading List](http://eightyfivepoints.blogspot.com/p/reading-list.html) by [Laurie Shaw](https://itc.cfa.harvard.edu/people/laurie-shaw).
- https://github.com/josephmisiti/awesome-machine-learning

---
## Contact
For any questions, please reach out to [Yi Zhen](https://twitter.com/zhenyisx?s=20) (zhenyisx@gmail.com).
