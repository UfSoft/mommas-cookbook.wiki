# Initial Requirements

## A scrapper (dip detector)
### Candle store
* store 60min candles with volume 
* add new candles as soon as they are available


Notes:
* candles are retrieved via websockets
* need to check if earlier data is complete and correct
* Generic exchange integration (crypto first, Forex later)
* more candles to detect/update support in a later stage

## Dip / Bottom detection
* executed each time a new candle is available
* algo dip/bottom detection based on candle + volume profile > gives entry / exit signals

# Order handler  
Either
* Wrapper to launch passivbot instance
* write a new bot to place and handles orders
