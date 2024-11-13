13/11/24

My version of the grabby aliens model has a fair few edits.

Hard steps are quantified in my model. Abiogenesis, eukaryogenesis, cell differentiation, complexity explosion (á la Cambrian. Or Avalon), exaptions to cumulative cultural evolution (Mussini, 2023), sophonce. Not all of them are exponential, though this may change. I feel like a normal distribution fits some of them better, purely vibes based.

I think eukaryogenesis should have an expected time a couple order of magnitudes higher than the actual time it took to complete on Earth. I've selected 684.19 byr as a good figure for it. 

I love how if you have a worldbuilding project you can pin down unknown quantities however precisely you like. May be plus or minus however many millions of years or whatever other unit, but in my world what I say goes. Boom, the universe started on this precise year. I've set up a script to pseudo-randomly pin down these sorts of values, with 42 as the seed. 

A major design philosophy for me here is: It's not reality, but until we know better it might as well be. 

Anyway, given that I can't find any model for chained steps with normally distributed completion times, I've made my own. Generalisable to any PDF. Although there is a caveat that due to it being on a python script it has to be discrete rather than continuous and use manual integration. I have optimised the hell out of it (praise numpy). The script runs, only takes a few seconds to find the expected distribution of any evolutionary step (except sophonce itself) from 0 to 100 byr of a habitable planet (assuming it doesn't die first). Ideally it'd run up to 10000 byr but by my calculations that would eat around 7500 GB of RAM. I don't need as much timestep precision that far out, so I can just manually scrape distribution arrays, multiply timestep and timespan by 10, run it again, repeat as needed.