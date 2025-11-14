# Quantitative-Event-Driven-Trading-Algorithm

## Data Pipeline

- Pull quarterly earnings call transcripts

- Pull quarterly fundamental results (EPS, Rev, Surprise %)

- Pull complementary market data (prices, volumes, etc.)

- Process & store them in Supabase/Postgres

## NLP Feature Engineering

- Compute sentiment, embeddings, and narrative vectors from transcripts

- Extract surprise tone, guidance tone, executive certainty, etc.

- Build a clean ML-ready dataset

## Quant Research + Trading Logic

- Build signals for 2–10 day swing trades using:

- Tone score deltas

- Earnings surprise vs sentiment mismatch

- Guidance sentiment

- Price reaction abnormal returns

- Backtest using a proper event-driven engine

- Produce metrics: Sharpe, drawdowns, hit rate, PnL curves

## Deployment / System Design Layer

- FastAPI for serving:

- Latest model predictions

- Backtest results

- Feature store queries