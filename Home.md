Welcome to the MetabolicFluxAnalysis.jl wiki!

# Introductory example
(can be found in /datasets/antoniewicz_toy_network/run_toy_network.jl):

## Input File
We consider the following toy experiment, specified in .fluxi format (see here for a specification)

```
SpeciesStart:
sA:3
sB:3
sC:2
sD:3
sE:1
sF:3
SpeciesEnd:

FluxesStart:
R01 : sA(1-2-3) --> sB(1-2-3)
R02 : sB(1-2-3) --> sD(1-2-3)
R03 : sD(1-2-3) --> sB(1-2-3)
R04 : sB(1-2-3) --> sC(2-3) + sE(1)
R05 : sB(1-2-3) + sC(4-5) --> sD(2-3-4) + sE(1) + sE(5)
R06 : sD(1-2-3) --> sF(1-2-3)
R_Ain  : * --> sA
R_Eout :  sE(1-2-3) --> *
R_Fout :  sF(1-2-3) --> *
FluxesEnd:

MeasurementsSetStart:{MassDistribution_01}
sF[1,2,3] {
M=0 : 0.0001  , 0.01 , 0
M=1 : 0.8008  , 0.01 , 0
M=2 : 0.1983  , 0.01 , 0
M=3 : 0.0009  , 0.01 , 0
}
MeasurementsSetEnd:{MassDistribution_01}

SubstrateConfigurationStart:{SC_010}
sA : (0,1,0)=1.0
SubstrateConfigurationEnd:{SC_010}
SubstrateConfigurationStart:{SC_010_B}
sA : (0,1,0)=0.99 ; (0,1,1)=0.01
SubstrateConfigurationEnd:{SC_010_B}

LinearConstraintsSetStart:{ConstraintsExchange}
R_Ain = 100
R_Eout > 0
R_Fout > 0
LinearConstraintsSetEnd:{ConstraintsExchange}
```

## General workflow for setting up the analysis

Analyzing stationary labeling experiments (given experimental data and given a network) usually involves the following steps:

0. Load all data, i.e.:
   1. The network
   2. The substrate configuration
   3. The measurements (i.e. fragments for which we have mass distribution data)
   4. Linear constraints on the fluxes
1. Init the forward simulation (based on the network and the substrate configuration, and given a list of target fragments that we want to simulate)
2. Init a some "flux map evaluator" which evaluates the fit between simulation results based on the flux map and the measured data
3. Parametrize the flux space, i.e. the set of feasible flux maps. This space is given by the steady state assumption, irreversibility assumptions, and potentially additional linear constraints. This parametrization involves multiple steps:
   1. Collect all linear constraints
   2. Find the minimal affine subspace which contains the flux space, to get a "full-dimensional" representation of it.
   3. Optimize the geometry of the resulting polytope, i.e. "round" it.
4. Analyze the flux space, i.e. find all regions where simulation and measurements fit well.


With MetabolicFluxAnalysis.jl it is quite convenient to perform the steps 1 to 3 (we will talk later about step 4).

To load the data, and to initialize everything related to evaluating the fit between simulation and labeling data, the following code suffices:
```
# load input file
fluxi_1_f = open("datasets/antoniewicz_toy_network/toy_network_01.fluxi")
fluxi_1_s = readstring(fluxi_1_f)
fluxi1 = MetabolicFluxAnalysis.parseFluxi( fluxi_1_s )
# create an evaluator for the forward simulation
ilee_1 = MetabolicFluxAnalysis.create_julia_ile_evaluator( fluxi1.net , fluxi1.substrate_configs["SC_010"] ,fluxi1.measurements["MassDistribution_01"] )
```
The ile evaluator (ilee_1) can evaluate flux maps to the mass distributions, or evaluate flux maps to the fit between simulated and measured data.

To create a parametrization of the flux space, we use the following code:

```
# create flux polytope:
fp1 = MetabolicFluxAnalysis.get_flux_polyhedron( fluxi1.net , fluxi1.linear_constraints["ConstraintsExchange"] , max_val=200 )

# parametrize the flux polytope
rfd_parametrization = MetabolicFluxAnalysis.get_rounded_fulldimensional_parametrization( fp1 ; remove_red_constr=1)
```
The parametrization and the ilee contain all information necessary to analyze the labeling experiment.


## Start analyzing the experiment

We can analyze this toy network e.g. by generating uniform samples over the flux polytope and evaluating them:
```
# generate some uniform samples over polytope (over the parametrized flux space):
xx = MetabolicFluxAnalysis.sample_unif_hr( rfd_parametrization.p_opt , rfd_parametrization.cheby_p_opt , 5000 , 1000 );
# transform samples from the domain space of the parametrization to flux maps:
xx_flux = MetabolicFluxAnalysis.eval_opt2raw(rfd_parametrization,xx)
```

[[https://github.com/lithom/MetabolicFluxAnalysis.jl/blob/master/datasets/antoniewicz_toy_network/example_2d_r02_r05.png|alt=2d analysis]]

This kind of analysis (just plotting projected samples in 2d) is only possible in this low-dimensional toy example. For real world problems, other methods have to be used.









