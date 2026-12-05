# Can we sort wines into natural groups by their chemistry?

## The business question
Can 176 Italian wines be grouped by two chemical measurements, phenols and flavanoids?

## The data
176 wine samples from the same region of Italy, made from different grape varieties. Each sample has 13 chemical measurements, with no missing values.

## What I did
I put both measurements on the same scale and tested 1 to 10 groups. I picked the point where adding more groups stopped helping much, then let the computer sort the wines into that many groups.

## What I found
Three groups work best: low, medium and high. Wines with more phenols also tend to have more flavanoids. The low and medium groups overlap a little, so those wines are harder to tell apart.

## Why it matters
New wine samples can be placed into the same groups based on their chemistry.

## Tools
Python, pandas, scikit-learn (K-means), matplotlib, seaborn
👉 [See my full notebook](projects/Project 5-William.ipynb)
