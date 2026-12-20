2. From Kalman filtering to FAST-LIO2
=====================================

How much should a LiDAR measurement change an IMU prediction? In surveying
terms, the prediction supplies approximate coordinates and their covariance.
The observation supplies a misclosure and a weight. We first solve this
adjustment for one coordinate, then carry the same argument into a moving
sensor frame.

2.1 Scalar Kalman filter
------------------------

Suppose a vehicle has predicted position :math:`\hat x^-=10` m with error
variance :math:`P^-=4` square metres. A sensor reports :math:`y=11` m with
noise variance :math:`R=1` square metre. Assume independent, unbiased errors.
The superscripts minus and plus denote estimates before and after the update.

Minimize the weighted sum of squared deviations. Differentiating with
respect to the unknown position gives

.. math::

   J(x)=\frac{(x-\hat x^-)^2}{P^-}+\frac{(y-x)^2}{R},
   \qquad
   \frac12 J'(x)=\frac{x-\hat x^-}{P^-}+\frac{x-y}{R}=0.

Collect the terms in :math:`x` and rearrange.

.. math::

   \hat x^+=\frac{R\hat x^-+P^-y}{P^-+R}
   =\hat x^-+K(y-\hat x^-),\qquad K=\frac{P^-}{P^-+R}.

The innovation is 1 m. The gain is 0.8, so the correction is 0.8 m
and the updated position is 10.8 m. The two independent errors enter the
updated estimate with weights :math:`1-K` and :math:`K`. Propagating their
variances gives

.. math::

   P^+=(1-K)^2P^-+K^2R
      =\frac{P^-R}{P^-+R}=0.8\ \mathrm{m^2}.

Now predict the next position. If the estimated displacement is 2 m and
its independent error variance is :math:`Q=0.5\ \mathrm{m^2}`, then

.. math::

   \hat x_{k+1}^-=10.8+2=12.8\ \mathrm m,\qquad
   P_{k+1}^-=0.8+0.5=1.3\ \mathrm{m^2}.

2.2 Multivariate Kalman filter
------------------------------

For a linear system, let :math:`w` denote process noise and :math:`\nu`
measurement noise. Assume zero means, covariances :math:`Q,R` and no
correlation with each other or the preceding estimation error.

.. math::

   x_{k+1}=F_kx_k+B_ku_k+G_kw_k,\qquad y_k=H_kx_k+\nu_k.

Subtract the prediction from the true state. The known input cancels,
leaving :math:`e_{k+1}^-=F_ke_k^++G_kw_k`. Taking the expected outer product
eliminates the cross terms by independence.

.. math::

   \hat x_{k+1}^-=F_k\hat x_k^++B_ku_k,\qquad
   P_{k+1}^-=F_kP_k^+F_k^\top+G_kQ_kG_k^\top.

The adjustment equations
~~~~~~~~~~~~~~~~~~~~~~~~

At the measurement epoch, set :math:`z=y-H\hat x^-` and
:math:`\delta x=x-\hat x^-`. Then :math:`z=H\delta x+\nu`.
Define :math:`\|a\|_W^2=a^\top Wa`. With Gaussian errors and positive
definite covariances, the posterior mode minimizes

.. math::

   J(\delta x)=\|\delta x\|_{(P^-)^{-1}}^2+
   \|z-H\delta x\|_{R^{-1}}^2.

Setting the gradient to zero gives the normal equations.

.. math::

   \underbrace{\left[(P^-)^{-1}+H^\top R^{-1}H\right]}_{\Lambda}
   \widehat{\delta x}=H^\top R^{-1}z.

To recover the Kalman gain, set :math:`S=HP^-H^\top+R`.
Multiplication gives :math:`\Lambda P^-H^\top=H^\top R^{-1}S`.
Thus both forms give the same correction.

.. math::

   K=\Lambda^{-1}H^\top R^{-1}=P^-H^\top S^{-1},
   \qquad \hat x^+=\hat x^-+Kz.

The updated error is :math:`e^+=(I-KH)e^- -K\nu`. Its covariance is

.. math::

   P^+=(I-KH)P^-(I-KH)^\top+KRK^\top=\Lambda^{-1}.

One observation, two corrections
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Suppose a point lies 0.30 m from a plane. Its linearized signed distance
is :math:`0.30+\delta p+2\delta\theta`, where the angular sensitivity is
2 m per radian. Use metres and radians throughout.

.. math::

   H=[1\quad 2],\quad z=-0.30,\quad
   P^-=\begin{bmatrix}0.04&0\\0&0.01\end{bmatrix},\quad R=0.01.

.. math::

   S=0.04+4(0.01)+0.01=0.09,\quad
   K=\frac{1}{0.09}\begin{bmatrix}0.04\\0.02\end{bmatrix},\quad
   Kz\simeq\begin{bmatrix}-0.1333\\-0.0667\end{bmatrix}.

The remaining signed distance is about 0.033 m. The observation has rank
one. The prior lets us estimate two corrections while the measurement
still constrains only one combination. This connects directly to
:doc:`rank-deficiency`.

2.3 Extended Kalman filter (EKF)
--------------------------------

For nonlinear dynamics :math:`x'=f(x,u,w)` and observation
:math:`y=h(x)+\nu`, propagate the estimate through the nonlinear model.
Expand the true dynamics about the current estimate and zero noise.

.. math::

   f(\hat x+e,u,w)\simeq f(\hat x,u,0)+
   \underbrace{\frac{\partial f}{\partial x}}_F e+
   \underbrace{\frac{\partial f}{\partial w}}_G w.

Subtracting :math:`\hat x'=f(\hat x,u,0)` gives the same linear error
propagation as before. At the predicted state, the observation becomes

.. math::

   z=y-h(\hat x^-)\simeq
   \underbrace{\left.\frac{\partial h}{\partial x}\right|_{\hat x^-}}_H e^-+\nu.

The previous gain and covariance equations now apply locally. The estimate
determines where the derivatives are evaluated. A large correction can make
the original linear approximation inaccurate.

2.4 Error-state Kalman filter (ESKF)
------------------------------------

The nominal state is the current estimate. The error state describes a
small change around it. For position, use addition. For a rotation from
the IMU frame to the world frame, use a right perturbation.

.. math::

   p=\hat p+\delta p,\qquad
   R=\hat R\exp([\delta\theta]_\times),\qquad [a]_\times b=a\times b.

Here :math:`R` denotes rotation. We use :math:`V` for measurement noise
covariance from here on. With accelerometer specific force :math:`a_m`
and gyroscope measurement :math:`\omega_m`, define

.. math::

   \hat a=a_m-\hat b_a,\qquad \hat\omega=\omega_m-\hat b_g,\qquad
   a^G=\hat R\hat a+\hat g.

Over a short interval with approximately constant world acceleration,

.. math::

   \begin{aligned}
   \hat R'&=\hat R\exp([\hat\omega\Delta t]_\times),\\
   \hat v'&=\hat v+a^G\Delta t,\\
   \hat p'&=\hat p+\hat v\Delta t+\tfrac12 a^G\Delta t^2.
   \end{aligned}

How attitude errors affect position
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Expand the acceleration and drop products of small errors. The identity
:math:`[\delta\theta]_\times\hat a=-[\hat a]_\times\delta\theta`
gives the attitude sensitivity.

.. math::

   \begin{aligned}
   \delta\dot v
   &\simeq\hat R(I+[\delta\theta]_\times)(\hat a-\delta b_a-n_a)
      -\hat R\hat a+\delta g^G\\
   &\simeq-\hat R[\hat a]_\times\delta\theta
      -\hat R\delta b_a+\delta g^G-\hat R n_a .
   \end{aligned}

Differentiating the right perturbation and using
:math:`\dot R=R[\omega_m-b_g-n_g]_\times` gives

.. math::

   \delta\dot\theta=-[\hat\omega]_\times\delta\theta-\delta b_g-n_g,
   \qquad \delta\dot p=\delta v.

A gyro bias can therefore tilt the estimated frame, distort the projected
acceleration and eventually move the estimated position.

Injection and reset
~~~~~~~~~~~~~~~~~~~

After estimating a correction, apply it to the nominal state.

.. math::

   \hat p^+=\hat p^-+\widehat{\delta p},\qquad
   \hat R^+=\hat R^-\exp([\widehat{\delta\theta}]_\times).

The new local error has zero estimated mean. Its uncertainty remains.
If the tangent coordinates change, transform the posterior covariance with
the reset Jacobian :math:`J_r` as :math:`P^+=J_rP_{\rm local}J_r^\top`.

2.5 Iterated error-state updates in FAST-LIO2
---------------------------------------------

The 23 local coordinates
~~~~~~~~~~~~~~~~~~~~~~~~

Use the implementation order. Let :math:`C,t` map LiDAR coordinates into
the IMU frame. The local state has seven three-dimensional blocks and two
gravity coordinates.

.. math::

   \delta x=(\delta p,\delta\theta,\delta\theta_C,\delta t,
   \delta v,\delta b_g,\delta b_a,\delta\gamma).

Differentiating :math:`g^\top g=g_0^2` yields :math:`g^\top\delta g^G=0`.
The gravity perturbation lies in a tangent plane. Write
:math:`\delta g^G=B_g\delta\gamma` with a local Jacobian of size
:math:`3\times2`. This constraint determines the state dimension.
Observability depends on the motion and measurements.

For a first-order teaching model, set :math:`F=I_{23}+F_c\Delta t`.
The nonzero blocks of the continuous error dynamics follow from Section 2.4.

.. math::

   \begin{aligned}
   (F_c)_{p,v}&=I,&(F_c)_{\theta,\theta}&=-[\hat\omega]_\times,
   &(F_c)_{\theta,b_g}&=-I,\\
   (F_c)_{v,\theta}&=-\hat R[\hat a]_\times,
   &(F_c)_{v,b_a}&=-\hat R,&(F_c)_{v,\gamma}&=B_g .
   \end{aligned}

For noise ordered as :math:`(n_g,n_a,n_{bg},n_{ba})`, the continuous
noise map :math:`G_c` sends the four blocks to attitude, velocity, gyro
bias and accelerometer bias with coefficients :math:`-I,-\hat R,I,I`.
With continuous white noise spectral density :math:`Q_c`, the first-order
covariance prediction is

.. math::

   P'\simeq FPF^\top+G_cQ_cG_c^\top\Delta t.

Here the nominal position retains a second-order time term while the
covariance uses a first-order approximation. Section 2.2 uses discrete
noise. For interval-average noise, :math:`G=G_c\Delta t` and
:math:`Q=Q_c/\Delta t` give the same leading term.

From a point to a row of the design matrix
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Let :math:`s_i` be a point after motion compensation to the scan end.
Hold the matched plane normal :math:`n_i` and a point :math:`q_i` on it
fixed during one linearization. Define :math:`u_i=Cs_i+t`.

.. math::

   r_i=n_i^\top(Ru_i+p-q_i).

Using right perturbations for both rotations gives

.. math::

   \delta r_i=n_i^\top\left(
   \delta p-R[u_i]_\times\delta\theta
   -RC[s_i]_\times\delta\theta_C+R\delta t\right).

These four coefficients form the first twelve columns of :math:`H_i`.
The last eleven entries are zero when the compensated point is held fixed.
Velocity and biases can still receive corrections through cross-covariances
in :math:`P^-H^\top`. Fixed extrinsics remove the corresponding corrections.

Why the prior stays fixed across iterations
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Start at :math:`x_0=\hat x^-`. At iteration :math:`j`, the candidate
state is :math:`x_j\boxplus d`. Its displacement from the original IMU
prediction is approximately

.. math::

   (x_j\boxplus d)\boxminus\hat x^-\simeq e_j+J_jd,\qquad
   e_j=x_j\boxminus\hat x^-.

Here :math:`J_j` maps the current local increment into the prior error
coordinates. Stack the point residuals into :math:`r_j` and their rows
into :math:`H_j`. Minimize

.. math::

   \|e_j+J_jd\|_{(P^-)^{-1}}^2+\|r_j+H_jd\|_{V^{-1}}^2.

Differentiation yields a 23-dimensional linear system.

.. math::

   \begin{aligned}
   \Lambda_j&=J_j^\top(P^-)^{-1}J_j+H_j^\top V^{-1}H_j,\\
   \Lambda_j d_j&=-J_j^\top(P^-)^{-1}e_j-H_j^\top V^{-1}r_j,\\
   x_{j+1}&=x_j\boxplus d_j .
   \end{aligned}

At the first iteration, :math:`e_0=0` and :math:`J_0=I`. Setting
:math:`z=-r_0` recovers Section 2.2. Later iterations retain the prior
displacement term. Reusing the posterior as a new prior on each iteration
would count the same scan repeatedly.

At convergence, the inverse final normal matrix approximates the posterior
covariance in the linearization coordinates. Express it in the updated
tangent frame as in Section 2.4. The next IMU interval starts from this
updated estimate and covariance.

For the :ref:`CARLA FAST-LIO2 experiment <fastlio-study>`, a useful check
is to log the correction norm at each iteration and confirm that the
prediction covariance stays fixed for that scan.

References
~~~~~~~~~~

* `FAST-LIO2, Section IV and Algorithm 1 <https://arxiv.org/abs/2107.06829>`_
* `FAST-LIO state definition and dynamics <https://github.com/hku-mars/FAST_LIO/blob/main/include/use-ikfom.hpp>`_
* `Quaternion kinematics for the error-state Kalman filter <https://arxiv.org/abs/1711.02508>`_
