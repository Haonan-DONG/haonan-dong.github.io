1. Rank deficiency in surveying and OpenVINS
============================================

Which changes leave all measurements unchanged? A survey network can lack
a constraint on its shape. A visual-inertial filter can make a direction
appear constrained even when no sensor measures it. Both problems become
visible when we examine the null space.

Rank, null spaces and redundancy
-------------------------------------------------------

What can the observations determine?
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

For a linearized observation model :math:`\delta l=A\delta x+\epsilon`, let
:math:`A\in\mathbb R^{m\times u}` have rank :math:`k`.
The right null space contains parameter changes that produce no first-order
observation change. The left null space gives independent consistency checks.

.. math::

   d=\dim\ker A=u-k,\qquad r=\dim\ker A^\top=m-k.


The two null spaces
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* **Right null space.** If :math:`Av=0`, changing the parameters along
  :math:`v` leaves the predicted observations unchanged to first order.
* **Left null space.** If :math:`w^\top A=0`, then
  :math:`w^\top\delta l=w^\top\epsilon`. This combination tests the
  consistency of the observations independently of the parameter correction.

For example, the three directed height differences around a closed triangle
should sum to zero. This gives one check. Adding the same height to all three
stations leaves every difference unchanged. This gives one unobservable
direction. The two counts happen to agree here, but in general they differ.

Geometry of a four-point survey network
-------------------------------------------------------

Why can twelve distance measurements leave a four-point network underconstrained?

Perimeter measurements
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Place A, B, C and D at (0,0), (1,0), (1,1) and (0,1). Treat all eight coordinates
as unknowns. Measure each perimeter edge three times. For distance :math:`d_{ij}`,
the linearized observation is the relative displacement projected onto the edge.

.. math::

   \delta d_{ij}=\frac{(p_j-p_i)^\top}{\|p_j-p_i\|}
   (\delta p_j-\delta p_i).

In coordinate order :math:`(x_A,y_A,x_B,y_B,x_C,y_C,x_D,y_D)`, one round gives

.. math::

   B=\begin{bmatrix}
   -1&0&1&0&0&0&0&0\\
   0&0&0&-1&0&1&0&0\\
   0&0&0&0&1&0&-1&0\\
   0&-1&0&0&0&0&0&1
   \end{bmatrix},\qquad A=\begin{bmatrix}B\\B\\B\end{bmatrix}.

Each row of B has a distinct pivot. Repeating the rows leaves the rank at four.
Three null directions correspond to two translations and one rotation.
The fourth lets the top edge slide sideways to first order.

.. math::

   v=(0,0,0,0,1,0,1,0)^\top,\qquad Av=0.

Adding a diagonal
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The diagonal AC responds to this motion.

.. math::

   a_{AC}=\frac{1}{\sqrt{2}}(-1,-1,0,0,1,1,0,0),\qquad
   a_{AC}v=\frac{1}{\sqrt{2}}.

The new row raises the rank to five. Redundancy stays at eight because
the new measurement resolves the deformation. A fourth perimeter survey
would increase redundancy while leaving the deformation undetectable.

.. _math-openvins:

Observability in OpenVINS
-------------------------------------------------------

The survey example had one extra null direction. In visual-inertial estimation,
linearization can instead hide a genuine null direction. How do we check this over time?

The observability matrix
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

For a dynamic model, propagate each measurement Jacobian back to the same
initial error state using the state transition matrix.

.. math::

   \mathcal O=\begin{bmatrix}H_0\\H_1\Phi_{1,0}\\H_2\Phi_{2,0}\\\vdots\end{bmatrix}.

First-estimate Jacobians
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

With a gravity-aligned world frame, sufficiently rich motion and no absolute
references, global translation and yaw leave visual-inertial measurements
unchanged. Inconsistent linearization can make yaw appear observable.
OpenVINS uses first-estimate Jacobians to preserve these four directions.

**Engineering check.** In the :ref:`CARLA experiment <carla-openvins-run>`,
compare repeated runs with and without FEJ. Inspect yaw uncertainty alongside
trajectory error. A smaller covariance alone cannot demonstrate better accuracy.

See the `OpenVINS FEJ derivation <https://docs.openvins.com/fej.html>`_.
