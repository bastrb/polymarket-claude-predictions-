 # Polymarket AI Predictions

  AI-powered prediction market analysis on [Polymarket](https://polymarket.com),
   assisted by Claude (Anthropic).
  Every prediction is fully documented with sources, reasoning, confidence
  level, and tracked outcome.

  ---

  ## How It Works

  For each market analyzed:

  1. **Real-time data collection** — current price, latest news,
  geopolitical/economic context
  2. **Bayesian analysis** — historical base rates + current catalysts
  3. **Pricing comparison** — identify mispriced markets vs Polymarket odds
  4. **Prediction with confidence score** (out of 10)
  5. **Outcome tracking** — updated after market resolution

  ---

  ## Repo Structure

  polymarket-ai-predictions/
  ├── predictions/
  │   ├── open/        → active markets (prediction filed, awaiting resolution)
  │   └── closed/      → resolved markets (outcome + ROI recorded)              
  ├── templates/                                                                
  │   └── prediction_template.md                                                
  ├── TRACKER.md       → global performance dashboard                           
  └── METHODOLOGY.md   → full analytical framework                              
     
  ---                                                                           
                                                                                
  ## How to Use This Repo                                                       
                                                                                
  ### Submit a market for analysis                                              
                                                                             
  Provide Claude with:
  - The Polymarket market URL
  - Available options (YES/NO or multiple)
  - Current odds (%)                                                            
  - Market deadline
                                                                                
  Claude will:                                                               
  - Search for real-time information
  - Analyze the pricing vs estimated probability
  - Deliver a fully documented prediction                                       
   
  ### Reading the confidence score                                              
                                                                             
  | Score | Meaning |
  |---|---|
  | 8-10/10 | Strong signal, clear edge identified |
  | 6-7/10 | Moderate signal, standard position size |                          
  | 4-5/10 | Uncertain, small position or pass |                                
  | < 4/10 | Pass recommended |                                                 
                                                                                
  ---                                                                           
                                                                             
  ## Updating the Tracker                                                       
   
  After each market resolves, you need to manually update two files:            
                                                                             
  **1. Move the prediction file:**                                              
  - From `predictions/open/` → `predictions/closed/`
  - Fill in the **Result** and **ROI** fields at the bottom of the file         
                                                                             
  **2. Update `TRACKER.md`:**                                                   
  - Move the entry from the "Open" table to the "Resolved" table             
  - Record the outcome (Correct / Incorrect) and ROI                            
  - Update the global summary metrics at the top
                                                                                
  > Example: if the WTI $100 market resolves YES on March 31 and the odds were  
  68%, the ROI on a $100 position would be approximately +$47.
                                                                                
  ---                                                                        

  ## Global Performance

  See [TRACKER.md](./TRACKER.md) for the full performance dashboard.            
   
  ---                                                                           
                                                                             
  ## Disclaimer

  This repository is for educational and analytical purposes only.
  All investments carry risk. Never bet more than you can afford to lose.
