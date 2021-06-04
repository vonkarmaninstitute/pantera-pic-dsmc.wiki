## Domain Setup
~~~
 Dimensions: [DIMS]
~~~
Number of dimensions of the simulation. This also affects the set-up of the matrix for Poisson's equation.

Currently, only 1D3v (DIMS = 1) and 2D3v (DIMS = 2) simulations are supported.
~~~
 Axisymmetric: [T/F]
~~~
For 2D simulations, if set to TRUE, the code will run an axisymmetric simulation. Extension in the domain in the $`z`$ direction is given in the input in radians. For more information on how the axisymmetric simulation works, please consult the [axysimmetric simulations](Axisymmetric_simulations) page.
~~~
 Grid_file: [FILENAME]
~~~
Use this command if you want to input an external [grid file](Grid file). Rectilinear nonuniform grids are supported for the moment.
~~~
 Domain_limits: [XMIN XMAX YMIN YMAX ZMIN ZMAX]
~~~
This command is required if no grid file is specified. The limits of the simulation box should be given in the order shown. This implies XMIN $`<`$ XMAX, YMIN $`<`$ YMAX, ZMIN $`<`$ ZMAX.
~~~
 Number_of_cells: [NX, NY, NZ]
~~~
This command is also required if no grid file is specified. The number of cells should be given in the order shown. The minimum number of cells is of course 1, and the grid spacing is uniform in each direction.
~~~
 Domain_periodicity: [BOOL_X_PERIODIC BOOL_Y_PERIODIC BOOL_Z_PERIODIC]
~~~
Specifies whether the domain should be periodic in the $`x`$, $`y`$, and $`z`$ direction.

Note: It would be a good idea to group all these boundary conditions, or to reformulate the input, as it is redundant at the moment.
~~~
 Domain_specular: [BOOL_SPECULAR]
~~~
Specifies whether the domain should produce specular reflections in the $`x`$, $`y`$, and $`z`$ direction.
~~~
 Domain_diffuse: [BOOL_DIFFUSE]
~~~
Specifies whether the domain should produce diffuse reflections in the $`x`$, $`y`$, and $`z`$ direction.

The temperature of the Maxwellian distribution is specified by the command `Boundary_temperature: [BOUNDTEMP]`
~~~
 Domain_react: [BOOL_REACT]
~~~
Specifies whether the domain should produce chemical reactions in the $`x`$, $`y`$, and $`z`$ direction. 

Wall reactions are specified in a text file, which is given to the program using the `Wall_reactions_file: [WALL_REACTIONS_FILENAME]`


## Numerical Parameters
~~~
 Fnum: [FNUM]
~~~
Sets the global macroparticle weight. This is the number of real particles represented by a single simulated particle.
~~~
 Timestep: [DT]
~~~
Sets the time step [s] of the simulation.
~~~
 Number_of_timesteps: [NT]
~~~
Sets the total number of time steps that will be performed.
~~~
 RNG_seed: [RNG_SEED_GLOBAL]
~~~
Sets the seed for the [random number generator](Generating random numbers). Internally, the seed is modified for each MPI process.


## Output

Two types of output can be requested to Pantera: a dump of the position and velocity of all macroparticles, and a dump of macroscopic quantities sampled and averaged in the grid cells.

### Particle dump
~~~
 Dump_part_start: [DUMP_START]
~~~
Time step at which the dump of particles in the domain should be started. The path for the dumped particle files is set by the command `Particle_dump_output: [PARTDUMP_SAVE_PATH]`
~~~
 Dump_part_every: [DUMP_EVERY]
~~~
Interval for the dump of the particles.

### Grid dump
~~~
 Dump_grid_start: [DUMP_GRID_START]
~~~
Time step at which the dump of grid averaged macroscopic quantities should be started. 
~~~
 Dump_grid_avgevery: [DUMP_GRID_AVG_EVERY]
~~~
Interval for the dump of the grid averaged quantities.
~~~
 Dump_grid_numavgs: [DUMP_GRID_N_AVG]
~~~
Number of time steps over which the macroscopic quantities should be averaged.

By default, Pantera will compute the following per-species quantities:

- `number_particles` number of simulated particles per cell
- `nrho_mean` number density
- `vx_mean`, `vy_mean`, `vz_mean` components of drift velocity
- `Ttrx_mean`, `Ttry_mean`, `Ttry_mean` components of translational temperature
- `Ttr_mean` translational temperature
- `Tvib_mean` vibrational temperature
- `Trot_mean` rotational temperature
- `E_X`, `E_Y`, `E_Z` components of the electric field
- `PHI` electric potential
- `num_cumulated_one` number of steps over which macroscopic quantities that require at leas one particle in the cell were actually averaged.
- `num_cumulated_two` number of steps over which macroscopic quantities that require at leas two particles in the cell were actually averaged.
~~~
Perform_checks: PERFORM_CHECKS]
Checks_every: CHECKS_EVERY
Stats_every: STATS_EVERY

 Bool_PIC: [T/F]
Epsilon_scaling: EPS_SCALING
~~~
## File output
~~~
Flowfield_output: FLOWFIELD_SAVE_PATH
Particle_dump_output: PARTDUMP_SAVE_PATH
~~~
##  Multispecies
~~~
 Species_file: SPECIES_FILENAME
~~~
~~~
Def_mixture: MIXTURE_DEFINITION
~~~
## Collision type
~~~
Collision_type: COLLISION_TYPE
MCC_background_dens: MCC_BG_DENS
MCC_background_Ttra: MCC_BG_TTRA
MCC_background_mixture: MCC_BG_MIX_NAME
VSS_parameters_file: VSS_PARAMS_FILENAME
VSS_parameters_binary_file: VSS_PARAMS_FILENAME
DSMC_collisions_mixture: DSMC_COLL_MIX_NAME
Reactions_file: REACTIONS_FILENAME
~~~
~~~
Initial_particles_bool: BOOL_INITIAL_SEED
Initial_particles_dens: NRHO_INIT
Initial_particles_vel: UX_INIT, UY_INIT, UZ_INIT
Initial_particles_Ttra: TTRAX_INIT, TTRAY_INIT, TTRAZ_INIT
Initial_particles_Trot: TROT_INIT
Initial_particles_Tvib: TVIB_INIT
Initial_particles_mixture: MIX_INIT_NAME
~~~

## Thermal bath
~~~
Thermal_bath_bool: BOOL_THERMAL_BATH
Thermal_bath_Ttr: TBATH
~~~       

~~~
Linesource: LINESOURCE_DEFINITION
~~~
~~~
Wall: WALL_DEFINITION
~~~
## MPI parallelization settings
~~~
Partition_style: DOMPART_TYPE
Partition_num_blocks: N_BLOCKS_X, N_BLOCKS_Y
~~~