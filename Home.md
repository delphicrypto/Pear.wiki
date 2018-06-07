# PEAR Whitepaper Outline/Notes

## Introduction 

* Problems with current system
	* Expensive
	* Bias
	* Slow
	* Not dynamic
	* Limited number of reviews
	* No incentive to reviewing
* Current approaches
	* Aletheia 
		* Decentralized but they have no plan
		* Seems sketchy with monetization
	* 	Centralized systems (need to read more)

## PEAR

* Ethereum-based 'ecosystem' for peer review.
* There are no identities or accounts, all participants are identified as public keys. Identities can be revealed off-chain by providing digital signatures.
* PEAR incentivizes scientists and laymen to contribute to peer-reviewed research by offering 'reputation' to users which submit high quality research and validate the work of others in a constructive manner.

### Reviews

* When someone submits a review, calls a smart contract and provides the following info:
	* Public key
	* Paper hash
	* Review score
	* Hash of review text
	* Reputation stake
* The review score is a numerical value representing the degree of 'impact' or importance of the contribution. We choose impact as the main metric as we believe the community is more likely to come to a consensus about the level of impact of a paper rather than 'quality' or 'scientific validity'. This is a number from 1 to 5. 5 being the most impactful and 1 being the least. In general we assume that all researchers are attempting to make their research as impactful as possible to their field.
* Attached to the review, users can provide the hash of a text-based justification for their score.
* Anyone can call the Review contract to submit a review for a paper as long as they have enough reputation to stake.

### Submitting
* A paper is submitted along with a stake (maybe you stake on the level of impact you think your paper will get?)
* Co-authors can provide their public keys and if their paper is given reputation they can use that reputation to submit their own papers later.

### Allocating Reputation

* Submitting a review means staking reputation points on the level of impact you believe a paper deserves.
* Each paper has a certain amount of reputation locked in.
* We imagine that each paper has 5 lines that reviewers can stand behind (one for each level of impact). 
* A reviewer 'stands in line' i.e. places his stake on the level he believes the community will converge to.
* If his stake is well-placed other reviewers will stand behind him in the same line. If is judgement fails him, few people will join his selected level of reputation.
* The reputation locked in the paper is distributed to the most populated stake level (or distributed proportionally to other impact slots as well).
* A reviewer that stakes more and earlier than others earns a larger portion of the reward. (maybe we can call this 'ordered voting'?) This discourages copy-cats from just agreeing with the most popular opinion to get an easy reward.
* The authors of the paper, if they included public keys receive reputation proportional to the level of reputation agreed upon by the community.
* This system is designed to allow for shifts in the importance of a paper in time. If a discovery is made years after a paper is published that improves its relevance, there is a potential for the community to update its belief on the impact of a paper by placing new reviews on a different impact slot. If enough reviews go to a new impact slot, the reputation from the previous slot is transferred to the new slot and the reviewers in the previous are debited (potentially giving them negative reputation).
* Note that there is no explicit requirement for reviewers to submit thought out textual reviews as the only thing used to allocate reputation is the numerical score. However, public reviews can be made visible to others and if they provide a convincing justification for the score of the review it is likely to convince others to submit reviews at the given impact level and thus it improves the chances of the original reviewer to receive the reputation reward.


### Initializing the community
* Since reputation is required to submit papers and to review them, there needs to be some public keys with initial reputation.
* Reputation cannot be transferred between accounts and it cannot be purchased for money.
* We plan to give private keys with an initial amount of reputation to known scholars in various fields as seed reputation.
* This seed group can then submit papers and include co-authors public keys who can receive reputation once the paper is reviewed and then go on to review other papers and submit their own.


### A user-friendly journal
* The only information that will be maintained on-chain will be public keys, paper hashes and reputation levels. 
* From this information, open-source front-ends can be built to provide user-friendly interfaces to browse papers by impact level, topic and see the corresponding reviews.

### TODO/Open Questions
* Updating/making changes to paper based on reviews.
* Will the text-based reviews focus too much on the impact and not enough on smaller details of the paper that may be important? i.e. presentation, scientific merit, etc.
* Is it cool that if opinion on a paper shifts but the initial opinion was well-founded at the time that the original reviewers get penalized? Maybe they should have had more foresight?
* Formulas for reputation allocation.
* How do we distinguish between a garbage paper and a low-impact paper? Maybe we have 0,1-5 where 0 means your paper is not valid science, and 1-5 are science but with varying degrees of impact.
* What is stopping someone with some reputation from submitting someone else's paper?


