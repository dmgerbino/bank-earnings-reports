# Closing prices for the share cards

Each `<TICKER>.csv` holds daily closes (`date,close`) for the 90 calendar days ending on that bank's release date. `scripts/og.py` draws the card's price line from it and computes the % change from the first to the last close in the window.

New series come from Google Finance's six-month chart, read one trading day at a time in the browser with no sign-in, as the README's `--prices` rule says; days with no trade carry the last traded close forward. Yahoo Finance now refuses this browser.

The first five series (PNC to BYFC) are the split-adjusted daily close as shown on Yahoo Finance's historical prices page (not dividend-adjusted). Stooq, Yahoo's chart API and Nasdaq's historical page were also tried but refused or rate-limited automated reads, so each series has one source.

| File | Window | Read from | Read on |
|---|---|---|---|
| PNC.csv | Jul 17 to Oct 15, 2026 | https://finance.yahoo.com/quote/PNC/history/ | Nov 14, 2026 |
| PNBK.csv | Aug 14 to Nov 12, 2026 | https://finance.yahoo.com/quote/PNBK/history/ | Nov 14, 2026 |
| OPHC.csv | Aug 14 to Nov 12, 2026 | https://finance.yahoo.com/quote/OPHC/history/ | Nov 14, 2026 |
| WSBF.csv | Aug 17 to Nov 13, 2026 | https://finance.yahoo.com/quote/WSBF/history/ | Nov 14, 2026 |
| BYFC.csv | Aug 17 to Nov 13, 2026 | https://finance.yahoo.com/quote/BYFC/history/ | Nov 14, 2026 |
| TYCB.csv | Aug 19 to Nov 16, 2026 | https://stockanalysis.com/quote/otc/TYCB/history/ | Nov 17, 2026 |
| LRBI.csv | Aug 19 to Nov 17, 2026 | https://www.google.com/finance/quote/LRBI:OTCMKTS | Nov 18, 2026 |
| EMYB.csv | Aug 19 to Nov 17, 2026 | https://www.google.com/finance/quote/EMYB:OTCMKTS | Nov 18, 2026 |
| MNMB.csv | Aug 24 to Nov 19, 2026 | https://www.google.com/finance/quote/MNMB:OTCMKTS | Nov 20, 2026 |
| SVBT.csv | Aug 13 to Nov 11, 2026 | https://www.google.com/finance/quote/SVBT:OTCMKTS | Dec 11, 2026 |
| BCTF.csv | Aug 7 to Nov 5, 2026 | https://www.google.com/finance/quote/BCTF:OTCMKTS | Dec 11, 2026 |
| UBCP.csv | Aug 6 to Nov 4, 2026 | https://www.google.com/finance/quote/UBCP:NASDAQ | Dec 11, 2026 |
| BSFO.csv | Aug 3 to Oct 30, 2026 | https://www.google.com/finance/quote/BSFO:OTCMKTS | Dec 11, 2026 |
| OAKV.csv | Aug 3 to Oct 30, 2026 | https://www.google.com/finance/quote/OAKV:OTCMKTS | Dec 11, 2026 |
| NASB.csv | Sep 17 to Dec 16, 2026 | https://www.google.com/finance/quote/NASB:OTCMKTS | Dec 21, 2026 |

TYCB trades thinly over the counter and Yahoo Finance could not be read for it, so its closes come from stockanalysis.com's history page (unadjusted close). Days with no trade carry the last traded price forward, starting from the Jul 30, 2026 trade at $58.05; 12 days in the window had trades.

LRBI and EMYB trade thinly over the counter, Yahoo Finance could not be read for them, and stockanalysis.com's history page would not load in this browser. Their closes were read one point at a time from Google Finance's six-month chart (each point's date, price and % change from the point before, so a skipped price change would show), then checked against YCharts, which shows only mid-October to mid-November and matched. Days with no trade carry the last traded price forward. LRBI starts from the Aug 17, 2026 trade at $162.00, and 20 days in its window had trades. EMYB starts from the Aug 18, 2026 trade at $22.35 and traded on most days.

MNMB trades thinly over the counter (about 600 shares a day). Its closes were read the same way from Google Finance's six-month chart, with the % change chain checked across every traded day from Aug 10 to Nov 20. The window ends Nov 19, the last full session before the release at 10:32 a.m. ET on Nov 20. Days with no trade carry the last traded price forward; 33 days in the window had trades, starting with Aug 24 at $57.00.

SVBT, BCTF, UBCP, BSFO and OAKV were published on Dec 11, 2026, about a month after their early-November releases. Their closes were read the same way from Google Finance's six-month chart, with the % change chain checked, on Dec 11. Days with no trade carry the last traded price forward. Traded days in each window: SVBT 25 (window ends Nov 11, the last full session before its 2:50 p.m. ET release on Nov 12), BCTF 48, UBCP 55 (window ends Nov 4, before its 11:00 a.m. ET release on Nov 5), BSFO 31 and OAKV 39. OAKV starts from its Jul 31 close carried into Aug 3. BSFO's Aug 3 close is the one implied by the Aug 4 point's % change, and its window ends Oct 30, the last session before its Nov 2 release.

NASB was published on Dec 21, 2026, four days after its Dec 17 release. Its closes were read the same way from Google Finance's six-month chart, with the % change chain checked across every traded day, on Dec 21. Days with no trade carry the last traded close forward; 37 days in the window had trades. The window ends Dec 16, the last full session before the 3:24 p.m. ET release on Dec 17. YCharts' NASB price page could not be read from here, so these closes have one source.

Add a row here whenever you add a CSV.
