 # Parameter Experimentation


 # Experiment 1: Temperature (0.2 vs 0.9)

# Prompt

Write a short paragraph about a future city.

# Temperature = 0.2

# Model Output:

The future city is designed for efficiency and sustainability. Renewable energy powers homes and public transportation systems. Smart infrastructure monitors traffic and energy use to reduce waste. Green spaces are integrated throughout the city to improve quality of life.

# Temperature = 0.9

# Model Output:

The future city shimmers beneath a lattice of solar glass, its towers wrapped in gardens that cascade like living waterfalls. Autonomous trains glide silently overhead while holographic street performers flicker in neon twilight. The air hums with drones, and the skyline pulses like a digital heartbeat.

# Brief Sentence Analysis

The low-temperature response is structured, predictable, and informational, while the high-temperature version uses vivid imagery and metaphor, showing greater creativity but slightly less restraint in tone.

# Experiment 2: Top-p (0.5 vs 1.0)

# Prompt

Write a short paragraph about a future city.

# Top-p = 0.5

# Model Output:

The future city relies on advanced technology to improve daily life. Clean energy systems power buildings, and automated transportation reduces traffic congestion. Urban planning emphasizes sustainability and efficient resource management.

# Top-p = 1.0

# Model Output:

In the future city, streets glow softly with embedded light panels that respond to footsteps. Vertical farms stretch toward the clouds, and AI curators redesign murals overnight. Markets float along elevated walkways where citizens trade ideas as easily as goods.

# Brief Sentence Analysis

Lower top-p produces a focused and conventional response with limited variation, whereas top-p set to 1.0 allows more diverse vocabulary and imaginative elements, increasing stylistic richness while maintaining coherence.

# Summary of Observed Effects

Lower temperature → more deterministic, clearer, and structured output

Higher temperature → more expressive, diverse, and creative language

Lower top-p → narrower vocabulary and safer phrasing

Higher top-p → broader lexical diversity and more exploratory descriptions