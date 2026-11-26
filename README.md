# flash_sas4_calc
Accurate flash SAS4 calculator

TO DO LIST/KNOWN ISSUES

        - my code sucks (unfixable)
        - class skills cooldowns are not factored into average dps calc
        - need to change dropdowns back to radio buttons?
        - capacity calc probably slightly wrong for low capacity pistols w/ mastery
        - average dps slightly wrong (i don't understand alber)
        - target system needs to be finished
        - pinpoint calculated incorrectly (?)
        - add remaining features: one shots until wave x, one clips until wave x, pierce, shielder dps, finish ttk, screenshot feature?, movement penalty, range slider/visualizer?
        - class skill cooldowns are not factored into ttk calc
        - need to make it so selecting a boss target automatically assumes shooting at boss
        - add min/max ttk?
        - add wallbang option for zerf (since ttk is wrong (isn't it just 2x dps since crits are tied to each?))
        - dot unaccounted for in ttk

Version 0.1
- Initial release

Version 0.2
- Fixed files not loading
- Fixed max everything buttons
- Fixed bug with Furie rps
- Fixed bug with Trident projectile count
- Resorted guns into categories
- Fixed semi-auto fire rates
- Fixed Hornet damage (there are bound to be other damage problems)
- Removed flamer mastery

Version 0.3
- Updated results formatting greatly
- Fixed T5 shotgun mastery not contributing to calculations
- Added temporary boss target checkmark for T3 AR mastery/Zerfallen half damage

Version 0.3.1
- Added pellet count multiplier to DoT

Version 0.4
- Added TTK calc for SNEs (will add other enemies + more ttk info later)

Version 0.4.1
- Fixed Zerfallen capacity bug

Version 0.5
- Fixed max everything on weapons to not set prem rarities to black
- Fixed dps for burst guns (i think)
- Fixed bcb and mastery adaptive not applying to ttk
- Prevented changing rarities on prem/cs guns
- Moved results table to the right for easier viewing (lmk your inputs on this)
- Reduced size of everything on the page to show all buttons/inputs without the need to scroll (lmk your inputs on this; it might be broken/buggy depending on your device)

Version 0.5.1
- Updated reload formula

Version 0.6
- Reverted UI changes in 5.0 since they didn't work on all devices
- DoT is now factored into ttk calcs
- Added wallbang option for zerf
- Added "NM SNE" and "Apoc SNE" qol buttons
- Selecting a necrosis target will now automatically check "shooting at boss"
- HVM 001 is now automatically selected upon reloading page (rather than no gun)
- Fixed reload formula (hopefully for real this time)
- Added more ttk stats
- Added more pages (just templates for now)
- Updated index page
