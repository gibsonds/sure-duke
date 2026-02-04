# Sure Duke 🎵

> *"Music is a world within itself, with a language we all understand"* - Sir Duke (Stevie Wonder)

An AI jamming partner that listens and adapts to what you're playing in real-time.

## The Vision

**Sure Duke** is an intelligent, responsive musical companion that:
- Listens to you play in real-time
- Understands musical context (key, tempo, style, harmony)
- Responds with complementary accompaniment
- Adapts to your playing dynamically
- Works locally with minimal latency (<10ms)

Named after Stevie Wonder's "Sir Duke" (itself a tribute to Duke Ellington), Sure Duke is the musical partner you can't see - but can definitely hear and feel.

## Why Not a Web App?

Real-time audio interaction requires **extremely low latency**. Web apps introduce:
- Browser audio stack overhead
- Network latency (even for cloud processing)
- JavaScript execution delays

**Sure Duke must be a native local application** to achieve professional-quality jamming latency.

## Core Features (Moonshot Ideas)

- 🎸 **Real-time audio input** - Listen to guitar/bass/keys/voice
- 🧠 **Musical understanding** - Detect key, tempo, chord changes, style
- 🎹 **Intelligent accompaniment** - Bass, drums, piano, horns, etc.
- 🔄 **Adaptive response** - Follows your lead, responds to your energy
- 🎚️ **Configurable** - Choose instruments, style, complexity
- 📊 **Visual feedback** - Show what it's hearing and playing
- 💾 **Session recording** - Capture your jam sessions
- 🎓 **Learning** - Improves by listening to your style

## How It Works (Conceptual)

```
Audio Input (Mic/Interface)
    ↓
Audio Analysis (FFT, pitch detection, onset detection)
    ↓
Musical Understanding (key, tempo, chord progression)
    ↓
Context & History (what's been played, patterns)
    ↓
AI Decision Engine (what to play next)
    ↓
Audio Synthesis (generate accompaniment)
    ↓
Audio Output (speakers/headphones)
    ↓
Loop (continuously adapt)
```

## Technical Challenges

1. **Ultra-low latency audio** (<10ms end-to-end)
2. **Real-time pitch/chord detection** (robust to noise, playing errors)
3. **Musical context understanding** (genre, feel, dynamics)
4. **Generative musical AI** (play musically appropriate responses)
5. **Multi-instrument orchestration** (balance, arrangement)
6. **Computational efficiency** (run on consumer hardware)

## Technology Stack (Proposed)

### Audio Processing
- **Rust** or **C++** for real-time audio (low latency)
- **JUCE** - Cross-platform audio framework
- **PortAudio** - Low-level audio I/O
- **Essentia** or **librosa** - Audio feature extraction

### AI/ML
- **PyTorch** or **TensorFlow** - Neural networks
- **Magenta** (Google) - Music generation models
- **RAVE** - Real-time audio variational encoder
- **MusicVAE** - Music generation and interpolation
- Custom models for style transfer and accompaniment

### Application
- **Native desktop app** (macOS, Windows, Linux)
- **Rust** or **C++** core (performance)
- **Python** bridge for ML models
- **Electron** or native UI (Qt, SwiftUI, etc.)
- **VST3 plugin** (optional - run inside DAW)

### Real-time AI Options
- **Edge ML** - Run models locally (TensorFlow Lite, ONNX Runtime)
- **GPU acceleration** - CUDA/Metal for neural inference
- **Model quantization** - Smaller, faster models

## Related Work / Inspiration

- **Band in a Box** - Algorithmic backing tracks (not adaptive)
- **iReal Pro** - Chord chart playback (not adaptive)
- **Google Magenta** - ML music generation research
- **Jammy** - AI jam partner (cloud-based, higher latency)
- **Looper pedals** - Record and overdub (not intelligent)
- **AKAI MPC Live** - Sampling and sequencing (not adaptive)
- **Ableton Live** - DAW with Follow Actions (limited adaptability)

## Differences from Guitar Scale Explorer

| Feature | Guitar Scale Explorer | Sure Duke |
|---------|----------------------|-----------|
| Platform | Web (GitHub Pages) | Native desktop app |
| Latency | Not critical | <10ms critical |
| Audio | Optional (looper) | Core feature |
| AI/ML | None | Core feature |
| Use case | Practice/reference | Live jamming |
| Interaction | Static patterns | Dynamic adaptation |

## Development Phases (Tentative)

### Phase 0: Research & Prototyping
- Audio I/O benchmarks (latency testing)
- Pitch detection evaluation
- ML model research
- Architecture design

### Phase 1: Audio Pipeline
- Real-time audio input/output
- Basic pitch detection
- Tempo detection
- Chord recognition

### Phase 2: Simple Accompaniment
- Rule-based bass lines
- Drum pattern generation
- Basic chord voicings
- No AI yet - algorithmic

### Phase 3: AI Integration
- Train/integrate ML models
- Style transfer
- Adaptive response
- Real-time inference optimization

### Phase 4: Multi-instrument
- Multiple accompaniment tracks
- Mixing and balance
- Instrument selection
- Orchestration logic

### Phase 5: Polish & Release
- UI/UX refinement
- Performance optimization
- Session recording/export
- Cross-platform builds

## Open Questions

1. **Latency target:** <10ms? <20ms? What's "good enough"?
2. **AI approach:** Pre-trained models? Train custom? Hybrid?
3. **Instrument focus:** Guitar-first? Multi-instrument from start?
4. **Style coverage:** Jazz? Rock? Blues? All genres?
5. **Complexity control:** Beginner mode vs. advanced mode?
6. **Commercial vs. open-source:** Monetization strategy?
7. **Hardware requirements:** Consumer laptop? GPU required?
8. **VST plugin:** Build as plugin first or standalone app?

## Status

🌙 **Moonshot** - Currently in ideation/research phase

## Contributing

This is a moonshot project. If you're interested in:
- Real-time audio processing
- Music information retrieval (MIR)
- AI/ML for music generation
- Building performant native apps

...and want to jam on this idea, reach out!

## License

TBD

---

**Related Projects:**
- [Guitar Scale Explorer](https://github.com/gibsonds/GuitarLLM) - Web-based scale practice tool

**Inspiration:**
- "Sir Duke" by Stevie Wonder (tribute to Duke Ellington)
- The idea of a musical partner you can't see, but can always count on
