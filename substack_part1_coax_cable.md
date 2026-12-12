# The Universe Is a Coax Cable

*What happens when you stop treating spacetime like an empty stage and start looking at it like an RF engineer.*

Physics has this open secret just sitting right on page one of every basic electromagnetism textbook.

We always talk about "empty space" like it's a blank void, but it really isn't. The vacuum has a real, measurable capacitance per meter (ε₀) and a real, measurable inductance per meter (μ₀). When you combine those two numbers, empty space ends up with a fixed characteristic impedance:

Z₀ = √(μ₀ / ε₀) ≈ 376.73 Ω

If you've ever tuned an antenna, laid out a high-speed PCB, or worked with a broadcast dummy load, that number should immediately catch your attention. Anything with distributed inductance, distributed capacitance, and a fixed characteristic impedance isn't just "nothing"—**it's a transmission line.**

Once you start treating spacetime like a 3D coaxial cable—where the speed of light (c = 1 / √(μ₀ε₀)) is just the line's velocity factor—three core ideas in physics instantly make sense:

- **Inertia is Inductance:** A signal on a perfectly matched, lossless line just glides along forever. Trying to accelerate an object means fighting the local inductance (L) of the spacetime line itself. Newton's F = ma is really just the mechanical version of back-EMF (V = L dI/dt).
- **Mass is an Impedance Mismatch:** A photon behaves like a pure traveling wave with a clean 376.73 Ω match (Γ = 0, zero rest mass). Matter is a localized discontinuity (Z_L ≠ Z₀) where ambient energy reflects and gets trapped in a high-VSWR standing wave. Rest mass (E = mc²) is simply that trapped reactive power sitting inside the mismatch.
- **Gravity is the Universe Healing a Mismatch:** Any mass loads up the inductance and capacitance of space around it, lowering the local velocity factor (which slows down clocks and bends light). Masses don't pull on each other through invisible forces; they drift together because combining their discontinuities drops the overall reflected power in the circuit, pushing the system closer to a 1:1 match.

If you plot a planet's gravity well on a **Smith Chart** using escape velocity as the reflection coefficient (|Γ| = v_esc / c), orbital mechanics starts looking a lot like standard RF work:

- **Deep space** sits at the dead-center bullseye (1.00:1 VSWR).
- **Earth’s surface** sits at **1.000075:1**—we're living on a nearly flat match, which is why everyday gravity feels so gentle.
- **Falling inward** traces an outward **counterclockwise** spiral toward higher reactive loading.
- **Circular orbits** form constant-VSWR circles, while a **Hohmann transfer** acts like a tapered impedance-matching network that bridges two rings.

**Next week in Part 2:** *Why spending billions on underground detectors won't ever turn up a Dark Matter particle—and how Dark Energy is really just return loss spanning 14 billion light-years.*
