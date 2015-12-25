Welcome to the FluidIntoGas wiki!

#### General
We simulate pressure in a porous rock into which fluid is injected using a vertical well (radial diffusivity equation). This has an exact solution with constant pressure at infinity. The code here allows more general boundary conditions and rock properties than is allowed in the exact solution. For example, I'd like to try putting gas in the matrix - as the fluid front expands, this gas will be compressed (against a non-porous boundary), treated as a boundary condition on pressure that moves with time.


#### Version 1.0 radialGas.py
We implement the basic code which just reproduces the exact solution using finite difference (method of lines) on a non-uniform grid. Running this code shows a comparison with the exact solution, which involves an exponential integral. The non-uniform grid is a clustering around the singular origin using a power law (power = 1.5 seems good) mapping. This enables good solutions at a 5 meter or more grid size (on the uniform grid).I see a couple percent error near zero but this is not due to the FD.I think this error is not a problem.
It was a challenge to set up the B.C. at r=0. Finally, I chose to omit zero from the grid and just model the Newman B.C as a finite difference constraint. I set up this constraint at t=0 and adjusted the "derivs" routine in the ODE interrogator to simply preserve the B.C. This would not work if flow were time-variable.