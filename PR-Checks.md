When I check over the Pull Request you submit there are several key things I check for.
* Layout of rooms (if any added or rooms moved around)
* Wormholes should be defaulted to LOCKED
* Making sure stockroom exits are deleted for player owned shops (Used the alias --delete known stockrooms-- to delete those down exits
* Checking of room doors (not a big factor but does help out from time to time)
* Verifying that special exits that should have been deleted with certain parts of the code do not get left in (this is mainly for eagle/atavian wings as there are problems from time to time where they persist by accident. Check with alias --spe list say duan-- if you see any in there those need to be manually deleted)
* Room marks. Room marks are a little weird in the aspect that whatever marks you have when you load in a new version of the crowdmap are retained and nothing new is added unless you do not have the marks that are contained in the crowdmap. The issue comes in where you do have more the standard ones that those will now be uploaded with the map file and be added to everyone's new crowdmap. There is already a basic standard list that I use and do not expand on unless needed which I will put below. If you have any extra over that please delete them before you save the map file for upload in the PR. The main reason I am forcing this standard is because with enough people who have different marks it can get out of hand quickly and it just begins to create issues with overlapping marks.

Here is the standard list which I enforce:
*   ashtan                 436
*   catacombs              36697
*   cyrene                 6298
*   delos                  1181
*   dun                    3886
*   eleusis                6738
*   excrucio               8121
*   flame                  2898
*   genji                  10095
*   grukai                 27931
*   hashan                 4472
*   inbhir                 10913
*   invidia                8162
*   ioje                   52029
*   istarion               22385
*   judgement              35548
*   kamleikan              9578
*   kunapi                 52123
*   kuthalebak             51850
*   letum                  8489
*   lhitsu                 52391
*   loramere               52516
*   meropis                1226
*   mhaldor                11400
*   moghedu                6
*   mourning               37797
*   myrinia                52554
*   mysia                  9869
*   newhope                24310
*   not                    1299
*   prialysh               50884
*   qboard                 23900
*   qerstead               52298
*   quaskan                50832
*   radak                  45519
*   revenant               7211
*   riagath                30234
*   rip                    3415
*   sirocco                30152
*   taryen                 21767
*   thera                  20386
*   tir                    1102
*   tree                   2898
*   ur                     50935
*   uw                     14594
*   wegava                 33127
*   yggdrasil              54133
*   yudhi                  5918