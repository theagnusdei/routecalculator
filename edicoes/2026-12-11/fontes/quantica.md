# A new protocol 'purifies' qubits to preserve their fragile states

- Editoria: Engenharia e Computação Quântica (`quantica`)
- Fonte: Phys.org — https://phys.org/news/2026-12-protocol-purifies-qubits-fragile-states.html
- Autor: Jennifer Chu
- Publicado: 2026-12-10T18:20:01+00:00
- Score: 7.788
- Imagem: imagens/quantica-a-new-protocol-purifies-qubits-to-preser.jpg | crédito: Phys.org | licença: © do veículo/autor original — uso SOMENTE com autorização ou como referência; considere substituir por imagem livre (NASA, ESA, Wikimedia, banco próprio)

## Outras coberturas
- https://thequantuminsider.com/2026/12/10/new-protocol-purifies-qubits-to-preserve-fragile-states/
- https://news.mit.edu/2026/new-protocol-purifies-qubits-to-preserve-their-fragile-states-1209

## Texto extraído

A new protocol 'purifies' qubits to preserve their fragile states
Get Instant Summarized Text (GIST)
Quantum purity amplification uses symmetry across repeated preparations to reduce noise without prior knowledge of the state or noise. On superconducting processors, the protocol improved fidelity by up to about 10 percentage points using up to five copies of a two-qubit state.
This summary was automatically generated using AI. Full disclaimer
Quantum computers store information in quantum bits, or qubits. Whereas today's classical bits represent information as one of two values, a single qubit, under the weird laws of quantum mechanics, can exist in superpositions of 0 and 1. An array of qubits, then, can be in a superposition of exponentially many combinations of 0s and 1s and in the future should be able to carry out far more complicated computations at much faster rates than today's classical computers can.
But qubits are also notoriously fragile. A qubit's interactions with its environment and with other qubits can generate noise that disrupts a qubit's value. Rooting out such noise is anything but straightforward: In another twist of quantum mechanics, any direct measurement of a qubit would cause its superposition to collapse. Dealing with noise has therefore been a central roadblock to advancing practical quantum computers.
Now, physicists at MIT have developed a method to weed out noise and preserve the quantum state of one or more qubits without needing detailed knowledge of the noise or the underlying quantum state.
"We know there is a theoretical advantage to quantum computing. The only thing keeping us from seeing this advantage in the real world is noise," says study author Zhaoyi Li, a graduate student in MIT's Department of Physics.
The researchers call the new approach a "quantum purity amplification" (QPA) protocol, which they present in a paper appearing in PRX Quantum.
They liken the approach to comparing multiple blurry photos of the same scene. In each photo, the blur, or noise, may be slightly different, while the actual scene remains the same. By overlaying the photos, the sameness among them emerges out of the noise, amplifying the scene's "pure" form.
The researchers tested a small-scale version of the QPA protocol on IBM's superconducting quantum processors, which comprise 156 qubits. The team applied QPA to up to five copies of a two-qubit state on the IBM system and found the approach boosted the state's fidelity by up to about 10 percentage points.
Though preliminary, the results demonstrate that QPA can be used in combination with other methods to efficiently reduce noise while preserving fragile quantum states. In principle, the method can be applied to quantum systems of arbitrary size, and the team plans to test the protocol on other platforms, including arrays of neutral atoms and trapped ions.
"We're contributing to a toolset of methods to reduce quantum noise," Li says. "All these tools can be at hand, and you can stack them together to reduce noise and bring useful quantum computing closer to reality."
The study's MIT co-authors include Takuya Isogawa, a graduate student in nuclear science and engineering; Caio Silva '26, a recent graduate in physics; and Isaac Chuang, the Julius A. Stratton Professor in Electrical Engineering and Physics, along with former MIT postdoc Honghao Fu of Concordia University in Montreal.
Hammer time
Scientists are finding ways to physically realize qubits in the form of electrons, atoms and photons. Certain properties of these particles can be prepared in a quantum superposition, making them suitable candidates for qubits. But noise in one qubit can quickly cascade into errors across many qubits in unpredictable patterns that are nearly impossible to trace, let alone erase.
"For a system of several thousand atoms, the noise could become extremely complicated," Li says. "The atoms could talk to each other when you don't want them to talk to each other, which could cause correlated errors."
To reduce noise, scientists have mainly applied quantum error correction, or QEC. This method protects a single qubit against noise by spreading its information across many qubits. To effectively implement QEC, scientists have to account for errors beginning before the qubits are prepared and continue doing so throughout the entire computation.
QEC typically involves redesigning the quantum circuit—the instructions for preparing qubits and performing computations—to encode a logical qubit's information across many physical qubits. The method relies on carefully structured codes and requires the quantum state to be encoded before it can be protected.
In contrast, the MIT team found that quantum purity amplification could provide a more agnostic, one-size-fits-all approach to reducing quantum noise.
"It's sort of a big-hammer approach," Li says. "The idea is that you're accepting the noise. After the computations are done, you synthesize the noisy states to remove the noise, as opposed to digging into the details of the computation."
The concept of quantum purity amplification has been around since the 1990s. Physicists then had toyed around with the idea of combining multiple noisy quantum states to produce a cleaner, purer state.
"There were indications this protocol would work, but beyond one or two qubits, no one knew the best possible way to do it," Li says.
Erasing blur
In their new study, the MIT team presents an efficient mathematical description of how to implement quantum purity amplification. As in the analogy of taking multiple photos of the same scene, the team's protocol calls for preparing the same quantum state multiple times. Each preparation may contain some random noise that is slightly different from the noise in the others. The protocol then brings together the noisy preparations of the same quantum state and preserves only what each preparation has in common.
"We can quantify what part of the quantum state is the same, what is different," Li explains. "We just throw away the difference as noise, and we keep a purer snapshot. Crucially, the entire process preserves the quantum nature of the qubits, which can be used in another computation."
As a demonstration, the team applied the protocol to a practical quantum circuit. The researchers utilized IBM's Marrakesh and Boston superconducting processors—experimental quantum computing chips that each comprise 156 qubits. Each qubit is an artificial atom known as a transmon—a microscopic, fabricated superconducting circuit that exhibits multiple energy states, similar to electrons in an atom. The quantum chip is connected to the cloud, which researchers can tap into and upload their protocols to test how the chip's qubits might respond.
Li and his colleagues uploaded the QPA protocol, which they implemented on five identical copies of a two-qubit state in the chip. The protocol presented the same general circuit, or a simple set of instructions for how each copy should be prepared. They assumed that, even when prepared in exactly the same way, each pair could experience different types and degrees of errors. To test the protocol under controlled conditions, the team also deliberately added varying amounts of noise.
After each copy settled into what should be the same prepared quantum state, the protocol carried out a process of symmetrization, overlaying the copies on one another, like blurry photos of the same scene. The protocol then effectively erased the blur without having to know the exact nature of the noise or the quantum state of each copy.
"We're not directly measuring the state. We're just removing the bad information and not touching the good part," Li says. "We boosted the fidelity by up to 10 percentage points or so."
"Quantum error correction engineers protection by construction, whereas purity amplification employs natural symmetries," says Chuang. "It's rare that a decades-old question has such a clean answer, and rarer still that you can run it on today's machines."
Publication details
Zhaoyi Li et al., Optimal Quantum Purity Amplification: A Top-Down Approach to Error Suppression via Symmetry and Reversibility, PRX Quantum (2026). DOI: 10.1103/xk9x-3741
This story is republished courtesy of MIT News (web.mit.edu/newsoffice/), a popular site that covers news about MIT research, innovation and teaching.
