# Reservoir module

Reservoir operation can be simulated with the reservoir module, which determines the daily inflow, outflow and storage of any reservoir in the catchment. A reservoir map should be provided in which the location of the dam of each reservoir is indicated using a nominal map (i.e., 1, 2, 3, 4, etc). 

The reservoir function and storage table is used to indicate if the simple (1) or advanced (2) reservoir operation should be applied to each reservoir and what the initial storage (Hm<sup>3</sup>) is at the start of the simulation. 

**Table 1: Reservoir function and storage**

| ID | Function | Initial storage |
| :--- | :--- | :--- |
| -99 | 1 | 2 |
| 1 | value1 | value2 |
| etc | etc | etc |

The simple reservoir parameter table contains the parameters for the reservoirs that use the simple reservoir function, based on Hanasaki et al. (2006): 

$$Q_{out} = k_r \cdot S_r\left[\frac{S_r}{S_{r,max}}\right]^{b}$$

In which Q<sub>out</sub> is the reservoir outflow (m<sup>3</sup> day<sup>-1</sup>) k<sub>r</sub> is the outflow coefficient (0.01 day<sup>-1</sup>), S<sub>r</sub> the actual storage (m<sup>3</sup>), S<sub>r,max</sub> the actual storage (m<sup>3</sup>) and b an exponent parameter (-). The exponent parameter is set to 1.5 in the original Hanasaki et al. (2006) equation, but was included in SPHY as an extra parameter to have more control on the reservoir operation. 

**Table 2: Simple reservoir table**

| ID | k<sub>r</sub> | b | S<sub>r,max</sub> |
| :--- | :--- | :--- | :--- |
| -99 | 1 | 2 | 3 |
| 1 | value1 | value2 | value3 |
| etc | etc | etc | etc |

The advanced reservoir parameter table contains the parameters for the advanced reservoir model. In this target-release reservoir formulation (Neitsch et al., 2009):

$$ Q_{\text{out}} = F_{\text{target}} \cdot \frac{S - V_{\text{p}}}{V_{\text{e}} - V_{\text{p}}} $$

Where Q<sub>out</sub> is the daily reservoir outflow (m<sup>3</sup> day<sup>-1</sup>), F<sub>target</sub> is the seasonal target release rate (m<sup>3</sup> day<sup>-1</sup>), equal to the maximum flood-season release F<sub>max</sub> (m<sup>3</sup> day<sup>-1</sup>) during the flood season and the downstream water-demand release F<sub>dem</sub> (m<sup>3</sup> day<sup>-1</sup>) during the non-flood season, S is the actual reservoir storage volume (m<sup>3</sup>), V<sub>p</sub> is the reservoir storage volume at the principal spillway (m<sup>3</sup>), and V<sub>e</sub> is the reservoir storage volume at the emergency spillway (m<sup>3</sup>).

**Table 3: Advanced reservoir table**

| ID | V<sub>e</sub> | V<sub>p</sub> | F<sub>dem</sub> | F<sub>target</sub> | Flood start | Flood end |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| -99 | 1 | 2 | 3 | 4 | 5 | 6 |
| 1 | value1 | value2 | value3 | value4 | value5 | value6 |
| etc | etc | etc | etc | etc | etc | etc |

# References
Hanasaki, N., Kanae, S., Oki, T., 2006. [A reservoir operation scheme for global river routing models](https://doi.org/10.1016/j.jhydrol.2005.11.011). Journal of Hydrology, 327(1-2), 22-41.

Neitsch, S. L., Arnold, J. G., Kiniry, J. R., Williams, J. R., 2011. [Soil and Water Assessment Tool Theoretical Documentation, Version 2009](https://swat.tamu.edu/media/99192/swat2009-theory.pdf). Texas Water Resources Institute Technical Report No. 406, Texas A&M University System, College Station, Texas, 647 pp.