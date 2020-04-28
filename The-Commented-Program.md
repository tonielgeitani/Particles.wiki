# The Commented Program
## Include file
These header files have been used and explained in previous examples.
<pre><code>
`#include <deal.II/grid/tria.h>`
`#include <deal.II/grid/tria_accessor.h>`
`#include <deal.II/grid/tria_iterator.h>`
`#include <deal.II/grid/grid_generator.h>`
`#include <deal.II/grid/filtered_iterator.h>`
`#include <deal.II/grid/grid_tools.h>`
`#include <deal.II/grid/grid_out.h>`

`#include <deal.II/base/bounding_box.h>`
`#include <deal.II/base/conditional_ostream.h>`
`#include <deal.II/base/mpi.h>`

`#include <deal.II/dofs/dof_handler.h>`
`#include <deal.II/dofs/dof_tools.h>`

`#include <deal.II/fe/mapping_q.h>`
`#include <deal.II/fe/fe_q.h>`

`#include <deal.II/base/index_set.h>`
`#include <deal.II/lac/trilinos_sparse_matrix.h>`
`#include <deal.II/lac/trilinos_block_sparse_matrix.h>`
`#include <deal.II/lac/trilinos_vector.h>`
`#include <deal.II/lac/trilinos_parallel_block_vector.h>`
`#include <deal.II/lac/trilinos_precondition.h>`

`#include <fstream>`
</code></pre>

These header files are needed for generating the particles, looping over them, moving them, and outputting the results.
<pre><code>
`#include <deal.II/particles/generators.h>`
`#include <deal.II/particles/particle_handler.h>`
`#include <deal.II/particles/data_out.h>`
</code></pre>

Class template std::tuple is a fixed-size collection of heterogeneous values.
<pre><code>
`#include <tuple>`
</code></pre>

This step is the same as all the other programs
<pre><code>
`using namespace dealii;`
</code></pre>
First, we have to declare the main class.


<pre><code>

</code></pre>
