Welcome to the ESPAT_S2S wiki! Here you can find meeting notes from monthly ESPAT S2S working group meetings. 

***


# January 7 2025
* Agenda item: Discuss moving to 2 hour-long meetings per month? (One with science presentation; logistic - github stuff?) Maybe logistic meetings are heavier at the beginning, fall off further in. 
* Canceling February meeting? (Or maybe meet two weeks after instead?) 

# December 3 2024

## Agenda
* Quick item: note taking
* Review of action items 
* Core project updates (Zhe and Meg) [[slides](https://docs.google.com/presentation/d/1ILPTrw_FTeFvflBmf6IW6IN4r-dVEt2yMMx3MkVVjko/edit?usp=sharing)]
* Focus topic: GitHub for collaboration and organization
* Core project update (Judith) 
* Suggestions for Jan topic? (Tues, Jan 7th)
 
## Notes 
_Note-taker: Rich_ @swrneale
* Suggested note taking rotation: Rich (today), Meg (Jan), Judith (Feb), Sebastian (Mar), Hui (Apr), Brett (May), Zhe (Jun), Steve (Jul), Abby (Aug), Yaga (Sep), James (Oct), Sasha (Nov)

Present: Meg, Yaga, Rich, Steve, Hui, Sebastian, Zhe, Sasha, Brett

- We'll work though the meeting members to take notes if possible
- Sign on to the github repo. [https://github.com/NCAR/ESPAT_S2S/](https://github.com/NCAR/ESPAT_S2S/) - all staff were able to access it

* Action items
-These will be displayed on the project page

1. Determine best approach for MPAS forcing
- We'll go with ERA5 (Yaga)
- Workflow: We will go with ECFLOW job scheduling (it used to be CYLC: setup, keeps track of multiple runs, timing information etc.) (**item closed**)

2. Input a bit more granularity
- Domi was requesting more detail in their deliverable list (monthly to quarterly)
- People will continue to populate Meg's document 

3. Core project update (Zhe and Meg)
Zhe's talk
- Focus on 2 land models (NOAA-MP coupled into MPAS version 5 - new version)
- Overview of differences between simulations with each
- 2-month long simulations 2021 summer (Jun/Jul)
- Test soil moisture (SM) in the initial conditions (ICs) (dry and wet states) 
- It is a modification of existing realistic ICs
- Start dates are consistent with Meg and Hui's focus time
- Metrics are being developed to get a quick sense of model behavior
- For temperature biases:
- Warmer NOAH-MP model is generally warmer (compared to NOAH and ERA5), even though it starts with a colder temperature
- Biases at t=0 zero at close to 3K in NOAH-MP and only about 1K colder in NOAH
- We are analyzing global 2-m temperature over land.
- Focusing on North America for the sensitivity experiments
- Noah-MP is much warmer in the central and east US compare to to NOAH for the whole simulation period, getting worse with time
- Vertical soil resolution the same between NOAH and NOAH-MP
- Worth noting the IC's come from GFS and not ERA5
- There are significant regional differences in the SM sensitivity experiments
- NOAH lumps surface quantities into one state for albedo that can be tuned. NOAH-MP has separate considerations of the land surface and vegetation
- LoCO metrics: 1, terrestrial leg, 2., atmospheric leg
- Sensible heat flux can elevate LCL greater than observed (ARM site, central Oklahoma)
- For the wet vs dry IC comparison there is stronger terrestrial leg coupling in NOAH-MP and stronger evaporation fraction SWC % 
- Will process global FluxNET data for a better comparison with these simulations.
- Regional coupling strengths:
- N. America: NOAH-MP changes from -ve land atmosphere coupling (NOAH) to stronger positive coupling.
- Summary:
- Models are out of the box
- Model-MP warmer and with stronger coupling strength compare to NOAH
- Next steps:
- Code review of MPAS-NOAA-MP
- Comprehensive evaluation and model benchmarking of MPAS-NoahMP 
- Could use CESM initialized experiments for a parallel comparison with a similar soil moisture sensitivity
- Action: Meg and Sasha will try to change the SM ICs to examine these sensitivities

Due to time will push most of Meg's update until January.
Judith is still working on understanding how MPAS initialization.

4. What do people feel about workflow, github or gdocs for notes?
- Google docs seems easier to comment on
- Let Domi know to set up templates for future meetings
- Baseline information about datasets, run setups, runs etc., should it be on the wiki? - yes
- People need to submit their run info here, could it be an issue?
- Meg will set up a template
- Issues could also be used for other tasks, we'll see how it goes
- Can we have guidance on the workflow for s2s simulations?
- Link the basic workflow from the ESPWG
- We do need to update for ERA5 initialization
- For next meeting: A discussion on how to provide the ensemble spread in MPAS initialed simulations.
- Should we use github discussions?
- Let's prototype it with the land-atmosphere metrics discussions

- Our action items will now be displayed on the projects board
- They can be in various states such as 'new', 'to do', 'in process', 'completed' etc.

5. Ideas for topics at the January meeting?
- Can Hui present on her SIMA case studies? Hopefully yes!
- And also the ensemble spread in MPAS initialed simulations

-Should we cancel the Feb 2025 meeting because of the CESM WGs. We'll revisit in January. 

# November 3 2024
Notes are on a shared [google doc](https://docs.google.com/document/d/1ovtXONRwnL_ZvGVQ9mMI-49MDDo-dcI7vYCX9Ihkbco/edit?usp=sharing).