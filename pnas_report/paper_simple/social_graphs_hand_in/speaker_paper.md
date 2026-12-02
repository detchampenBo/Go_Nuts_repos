# Does age matter in football?

Three-minute speaker script for the [presentation](presentation_s230654_s260114.pdf). Aim to change slides at the times below.

## Slide 1 · The question and the data · 0:00–0:55

When footballers change clubs, does age matter for where they go and how they’re covered? We compared players aged thirty or older with younger players. First, we asked how often their moves ended in the Premier League. Then, for Premier League signings, we asked how much Guardian coverage they got and whether the tone changed differently by age after the move.

We represented completed moves from Transfermarkt as a weighted directed graph. Clubs are nodes, edges point from origin to destination, and edge weights count transfers. We linked Guardian articles to signings by player name and signing date, looking at roughly a year on either side.

## Slide 2 · Premier League entry and the Guardian vocabulary · 0:55–1:55

The backbone on the left uses a disparity filter to highlight routes carrying an unusually large share of a club’s transfers. The colours show Louvain communities. The entry-rate comparison uses the full sample. About twelve percent of older players’ transfers ended in the Premier League, compared with fourteen and a half percent for younger players.

Our one-sided permutation test shuffled age labels within each origin club and season. About one in ten shuffles gave a gap at least as negative, so evidence against that conditional null was limited.

The table shows common words in the Guardian corpus. The Bing sentiment lexicon treats “penalty” as negative, even when it simply names a match event.

## Slide 3 · Guardian coverage and changes in tone · 1:55–3:00

Older signings drew more Guardian coverage both before and after the move. For sentiment analysis, we kept signings with enough text in both periods. RoBERTa was our main model because its sentence scores had the strongest Spearman rank correlation with human ratings.

The curves show smoothed monthly sentiment. For the main comparison, we calculated each signing’s after-minus-before change in mean sentiment, then compared the average change between age groups. Both groups’ scores fell slightly. The difference between the declines was six thousandths of a score unit. In our two-sided permutation test, about three quarters of the within-season shuffles gave a gap at least that large in either direction. We found no clear evidence that tone changed differently by age.
