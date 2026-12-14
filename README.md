# The Ellipsoid Method

This ISYE 6661 Linear Optimization final project visualizes how the ellipsoid method searches for a point satisfying a system of linear constraints in two or three dimensions.

To run the visualization, download the HTML file, open it in your browser, and choose **2D** or **3D**. The file runs offline. [Download the project file](Ellipsoid-Method.html?raw=1)

## Ellipsoid Construction

A cut through the center divides the current ellipsoid in two. Adjust the center, principal radii, and cut direction to see how a smaller-volume ellipsoid encloses the retained half. For a simple example, choose **2D**, click **Unit Ball**, and enable **Center displacement**. The new center moves one third of a radius toward the retained side. **Flip retained side** reverses the shift while preserving the area ratio.

## Affine Transformation

The two plots track the same test point and cut as the ellipsoid is mapped to the unit ball. Use **Reverse** and **Normalize** to move between the two coordinate systems. For an ellipsoid centered at $c$ with shape defined by $(x-c)^T A(x-c)\leq 1$, the forward map is $y=A^{1/2}(x-c)$. Move the test point and compare $(x-c)^T A(x-c)$ with $\lVert y\rVert^2$ under **Full transform**. Both equal one on the boundary.

## Set Constraints

Choose a preset such as **Offset polytope**, or select **Custom constraints** to enter your own linear inequalities or equalities. For a custom problem, the box half-width $R$ adds the bounds $-R\leq x_j\leq R$ in every coordinate. Click **Apply constraints** after editing. Switch between the original and normalized coordinates to see how the initial enclosing ball scales to the unit ball, then click **Open Simulator**.

## Algorithm Simulator

Use **Next step** to follow one iteration. The algorithm tests the current center, uses a violated constraint to choose a cut, constructs a new enclosure in unit-ball coordinates, and maps it back for the next center test. The **Iteration trace** identifies the constraint that supplied the cut. Use **Play** to watch successive iterations or the iteration slider to revisit an earlier one.

Try **Center feasible** to see the search stop at its first center, then **Inconsistent constraints** to see the volume stopping rule. The presets have a known lower bound on the volume of any nonempty feasible region. For custom constraints, volume tracks progress, and the simulator can finish with an **Undecided** result.
