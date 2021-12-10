## Generators
Current understanding:
* Babayaga 
   * simulates correctly mu+mu- production; computes cross section for the specified kinematic cuts
   * Does not include threshold effects according to C. Calame [eq. (2) in http://arXiv:0904.2225]
   * Treatment of weights to be understood
   * Radiative events can be generated
   * Simulates gammagamma (in case we want to use that for  relative normalization)
   * Bhabha can be simulated with cuts on the angle in the c.m. frame. Going to small angles in the c.m. frame results in unstable behaviour (xs divergence), which may be a problem to simulate the full contribution of radiative bhabha as a background to using gammagamma for normalization in the cross-section measurement.
* Whizard 
   * Simulates mumu and bhabha, including NLO (+1g). 
   * Threshold effects included?
   * Predicted cross section is larger than the one from Babayaga (both LO and NLO) - to be understood
* Camilla’s fastsim
   * Includes energy loss in target, kinematics of mu+mu- production, energy loss in air after target and detectors
   * configurable emittance of incoming beam
   * Simple model for simulated hits (smearings, efficiency loss due to overlapping clusters), track fit and vertex constraint
   * Computation of true and reconstructed, raw/corrected emittance

To be done:
* Compare kin distributions for mu and additional gamma between Babayaga and Whizard
* Understand difference in x-section coming from Babayaga and Whizard for LO and NLO. 
* Understand better what cuts are applied by Whizard for Bhabha and if a comparison with Babayaga is possible (which cuts?)
* Understand if threshold effects can be modelled/parametrized on top of prediction

## GEANT Simulation
### Filter for signal
* Develop a filter to select muon pair production events in e+ particle gun, in order to have a decent efficiency for generating mumu events [SR: done-being tested]
* Muon pair production modeled by GEANT takes into account energy loss of e+ while crossing the target and the consequent decrease in cross section. The cross-section is computed at Born level including SSS threshold enhancement [[link](https://geant4-userdoc.web.cern.ch/UsersGuides/PhysicsReferenceManual/BackupVersions/V10.6c/html/electromagnetic/electron_incident/AnnihiToMuPair.html)]. Additional photons are not simulated (TBC). A comparison with NLO generators like Babayaga would be useful. Given that the effective sqrt(s) varies because of energy loss a possible strategy could be:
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

