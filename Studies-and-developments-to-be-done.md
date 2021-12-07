## Generators
Current understanding:
* No generator includes threshold effects
* Babayaga 
   * simulates correctly radiative mu+mu- production; computes cross section for the specified kinematic cuts
   * Treatment of weights to be understood
   * Radiative events included
   * Simulates gammagamma (in case we want to use that for  relative normalization)
   * Unstable behaviour when simulating Bhaba with our kinematics (small angles in the c.m. frame); did not manage to sort it out with the author.
* Whizard 
   * Simulates mumu and bhabha (but not radiative). TBC: are angular cuts implicit?
   * Cross section: not clear how to get it (if it is possible)
* Camilla’s fastsim
   * Includes energy loss in target, kinematics of mu+mu- production, energy loss in air after target and detectors (?)
   * configurable emittance of incoming beam
   * Simple model for digitization (smearings, efficiency loss due to overlapping clusters) and track fit 
   * Computation of true, and reconstructed raw/corrected emittance

To be done:
* Check x-section from Babayaga (and possibly Whizard); understand weights
* Understand better what cuts are applied by Whizard for bhabha and if a comparison with babayaga is possible for cuts where it does not become unstable
* Would be nice to understand if threshold effects can be modelled/parametrized

## GEANT Simulation
### Filter for signal
* Develop a filter to select muon pair production events in e+ particle gun, in order to have a decent efficiency for generating mumu events
* Muon pair production modelled by GEANT takes into account energy loss of e+ while crossing the target  and the consequent decrease in cross section. However the cross section dependence is probably modelled in an approximate way, and radiative events (mumugamma) are likely not present.  A comparison with dedicated generators like Babayaga would be useful. Given that the effective sqrt(s) varies because of energy loss a possible strategy could be:
   * Produce babayaga samples at different energies around threshold
   * Produce GEANT filtered samples at corresponding energies with a thin target so that energy loss can be neglected (even without detectors for this study). Compare the rate of production with that predicted by the corresponding babayaga cross section. In case of differences, weights could be extracted to reweight GEANT events.
Kinematics should also match those from the corresponding Bagayaga sample, except for the presence of additional photons (probably a negligible effect, to be checked)
   * An alternative approach is to keep the full target length and categorize GEANT events in bins according to the incoming positron energy  before the collision. However, a comparison of the cross section is more difficult in this case.

### Simulation studies
* Acceptance: verify what is the acceptance for dimuons produced in the target, with realistic input beam spread and divergence and for  different energies
   * Fraction of dimuons crossing all detectors for events with incoming positron crossing the first three pixel planes
   * Tails in the position/angle of incoming positron beam may cause muons to be out of acceptance in detectors downstream the magnet. A cut on the the incoming positron direction/position could be applied at analysis level if needed. We want to have a situation where the acceptance that goes in the cross section computation is ~1 so that its uncertainty is a negligible systematic
Note that pixel stations are smaller than the target (2 modules 16.2 x 64.8 mm2 per layer -> 32.4 x 64.8 mm2 in total)
* Acceptance of the magnet may in principle also limit the overall acceptance (can be checked with Camilla’s code looking at the track position/angular spread at the magnet entrance)
* Track separation in the different detectors. This is easily studied with Camilla’s code for detectors before the magnet. Separation for the first GEM after the magnet may also be an issue?


### GEANT model improvements (geometry, digitization)
* Implement more realistic details for pixels (real dimensions, tilts, support structures).    Need to get the detailed XML geometry from Chromie.
* Detailed digitization code for pixels
   * An important effect to be modelled is the cluster size and its effect on very close-by muon pairs. A simple model to create non-resolved clusters below a given distance is now present. A more realistic parametric model could be implemented if we get more details from the Chromie team (and possibly a dedicated 2-muon sample with their simulation). Otherwise, the full detailed digitizaton/clusterization should be implemented, starting from their code.
* Detailed digitization of 10x10 GEMs and DTs
   * Not urgent; we can possibly live with smearings for the time being.
* Import full GEANT geometry for DTs and GEMs 
   * It may be an overkill to include all (e.g. DT geometry is very detailed, including I-beams, etc) so we may be enough with a simpler geometry
Implement final trigger detectors (once we converge on a design)

## Reconstruction and alignment
* Final pixel clustering will be eventually needed (import from Chromie)
* Develop  a simple combined reconsruction 
   * Standalone tracking in the various subdetectors and combination of the track segments in the full reco
* Alignment procedure with tracks
* Analysis to perform a full benchmark emittance measurement, including all relevant systematics

