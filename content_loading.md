# Content Loading
SpectrumAPI provides many functions related to un-cluttering Spectrum related content

## SpectrumAPI.add_content(card_table, content_type)
SpectrumAPI.add_content is the main interfacing method with SpectrumAPIS content loading allowing mods to define Spectrum related content
card_table - A table of properties for the card similar to what would be passed into SMODS.Joker or SMODS.Consumable it must contain a priority as a number value
***
content_type - The content type of the card which can be one of the following values:
* "mult_handtype_jokers" - +Mult Spectrum Hand Jokers
* "chips_handtype_jokers" - +Chips Spectrum Hand Jokers
* "xmult_handtype_jokers" - XMult Spectrum Hand Jokers
* {hand = ...} - Defines a Planet card for a spectrum related hand defined by the key
* Anything else - Defines Miscelaneous other content

## SpectrumAPI.get_mult_joker()
Gets the current Spectrum +Mult Joker

## SpectrumAPI.get_chips_joker()
Gets the current Spectrum +Chips Joker

## SpectrumAPI.get_planet(handname)
Gets the current Planet card for this Spectrum Hand

## SpectrumAPI.get_other(type)
Gets the current top card for this card type
