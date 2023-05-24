The dataset has been provided in class BDA-602 by the course instructor. Link to download the
<a href="https://teaching.mrsharky.com/data/baseball.sql.tar.gz" target="_blank">Baseball Dataset</a>.

The parent table has all info of each game that is in the data play by play. To our convenience, all the game
metrics have been grouped into different tables already in the dataset. Few tables that have been used for
our purpose in this project are `boxscore`, `game`, `pitcher_counts`, and `team_batting_counts`.

As in any dataset, this has issues too. For example, the target variable HomeTeamWins `HTWins` was supposed to be
generated from `boxscore.winner_home_or_away`.
But the data it has, is incorrect. Some rows do not match winner with their respective runs(not always greater).
Hence, target variable was generated using `boxscore.home_runs` and `boxscore.away_runs`. Only when home team runs
are greater, it was considered that home team won or 1, rest of the conditions equal or less is considered 0.

The data in columns about Caught Stealings and Stolen bases in all tables are all zeroes. They could be built from
innings table, but any features that require these columns are avoided in my project.

There are duplicate columns like forceout & force_out, flyout & fly_out, and lineout & line_out. They should be
combined(added) to use in any feature. As sometimes data is missing in forceout, only has zeroes, but same rows have
data in force_out, and rest of rows are all zeroes where the former had data. Hence, combining them would be
good approach. Similarly, for other columns mentioned. I have highlighted more mistakes in the data in the coming
sections, wherever applicable.