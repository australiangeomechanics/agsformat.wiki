# Overview
Guidance and the full AGS 4.1.1 format document with the Australian changes will be published here.

# Versions
See history here: https://github.com/australiangeomechanics/agsformat/releases

# Practical Guidance
## Point Load Test
Australian practice is for the logger to conduct Is(50) tests on rock core under field (not lab) conditions. The RPLT table is for Is(50) tests under lab conditions and it is cumbersome to create this data for field tests. So to make this better match Australian practice we created IPLT for Is(50) conducted under field conditions. IPLT has key headings LOCA_ID, IPLT_DPTH and IPLT_TESN.

## Is a core run a sample?
Now we have created IPLT, the answer is much easier to give.  A core run is not a sample. Create a SAMP record for sections of core that are sent to the lab, often these would be preserved and noted as such in SAMP_PREP.

## What SAMP_TYPE should be used for samples from an SPT split spoon?
Most commonly it is D.  It is very uncommon in Australia to use a liner, so SPTLS is unlikely.

