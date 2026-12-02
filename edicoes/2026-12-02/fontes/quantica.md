# Wireless communications technique improves quantum error correction in simulations

- Editoria: Engenharia e Computação Quântica (`quantica`)
- Fonte: Phys.org — https://phys.org/news/2026-12-wireless-communications-technique-quantum-error.html
- Autor: Adam Zewe
- Publicado: 2026-12-01T19:40:07+00:00
- Score: 6.594
- Imagem: imagens/quantica-wireless-communications-technique-improv.jpg | crédito: Phys.org | licença: © do veículo/autor original — uso SOMENTE com autorização ou como referência; considere substituir por imagem livre (NASA, ESA, Wikimedia, banco próprio)

## Outras coberturas
- https://news.mit.edu/2026/new-study-improves-error-correction-in-quantum-systems-1201

## Texto extraído

Wireless communications technique improves quantum error correction in simulations
Get Instant Summarized Text (GIST)
SOGRAND, a wireless decoding algorithm adapted for quantum Tanner codes, uses error probabilities to decode larger blocks in fewer iterations. In simulations, it reduced uncorrectable errors by more than 100-fold versus standard decoders without costly post-processing. Adding ordered statistics decoding lowered the error rate by another factor of 10.
This summary was automatically generated using AI. Full disclaimer
The qubits that process information in a quantum computer are so fragile and sensitive to noise that scientists must rapidly correct errors before they accumulate and derail a calculation.
A new technique developed by researchers at MIT and Northeastern University can identify and fix these errors much more quickly than traditional methods, which could someday improve the accuracy and scalability of a quantum computer. The research appears in Physical Review A.
Scientists protect quantum information by encoding it across a larger number of qubits, so they can still correct errors if one or a few qubits are destroyed.
The researchers introduced a speedier and more accurate way to decode larger chunks of qubits at once. It estimates the likelihood that an error occurred, rather than making a definitive choice, which gives this method more leeway to figure out what went wrong.
In simulations, the new method reduced the error rate in quantum computations by two orders of magnitude compared with a baseline approach while significantly accelerating the error-correction process. It is also more flexible than other techniques, making it easier to apply to a wider array of hardware setups.
In the long run, this error-correction approach could help quantum computers run the complex calculations needed to solve extremely complicated problems like materials simulation or financial modeling.
"This decoding technique was something that felt like it had been a well-understood problem for decades. But just taking a fresh look at the problem is worth it. The proof is in the proverbial pudding. We tried something new and got orders of magnitude improvements in error rate and convergence, which is really exciting," says Muriel Médard, the School of Science NEC Professor of Software Science and Engineering, a professor in the Department of Electrical Engineering and Computer Science (EECS), and a co-author of a paper presenting the new technique.
She is joined on the paper by lead author Lukas Rapp, an EECS graduate student; Eugene Tang, an assistant professor at Northeastern University; and Ken R. Duffy, a professor at Northeastern University.
Cracking the code
One popular way scientists protect quantum information from errors is to encode it using quantum Tanner codes. This technique involves adding redundancy to the system by spreading quantum information over a larger number of interconnected, or entangled, qubits arranged on a grid.
But scientists can't check these physical qubits for errors because that process would destroy them and the information they hold. Instead, they read indirect signals called "syndromes" to determine that something went wrong.
A decoding algorithm processes that syndrome data, guesses the most likely error by comparing the data to known error patterns, and determines the best way to correct it.
Traditional decoding methods check for errors in the grid sequentially, making fixed choices about whether each qubit failed. But because of the complex way qubits are interconnected, these techniques can get stuck in a mathematical loop, called a "trapping set," and fail to arrive at the right answer.
In addition, multiple error patterns cause very similar effects, so the decoder can fail to identify the right one. To avoid this problem, researchers often must use a computationally costly post-processing technique.
To accelerate and improve the process of quantum error correction, the MIT researchers adapted SOGRAND (Soft-Output Guessing Random Additive Noise Decoding), a more flexible decoding technique they previously developed for wireless communication.
This method uses a more generalized structure than other approaches, which allows it to decode much larger blocks of encoded qubits, called component codes, at once. This accelerates the decoding process and helps avoid trapping sets.
"We can leverage the fact that our coding method is more flexible to move away from some of these more constrained constructions that end up getting caught in these loops," Médard explains.
A generalized structure
SOGRAND is a universal decoding algorithm that can crack code by guessing the noise that affected the transmission.
Instead of making a strict guess about whether a certain qubit is correct, SOGRAND incorporates probability information into its guesses, ranking a set of possible error patterns from most to least likely. This probability information is known as a "soft output."
It passes this probability information back and forth across the component codes, refining its estimations through each iteration of the decoding process. In this way, it reduces the number of iterations needed and finds the right answer faster.
"The more you know about which qubits are likely to be in error, the more quickly you are going to get to the right answer, and the more likely that the answer you arrive at will be right. This soft output information is like a hint we can use to update our beliefs about the qubits," Médard says.
The soft output information also allows SOGRAND to evaluate the probability that it hasn't found the correct error pattern yet, helping it fix errors that other methods miss.
Taken together, these innovations enabled SOGRAND to outperform standard baselines.
In simulated experiments, SOGRAND reduced the number of unfixable errors by more than two orders of magnitude compared with standard baselines.
It also eliminates the need for a computationally costly and time-consuming cleanup process called ordered statistics decoding. When the researchers combined SOGRAND with ordered statistics decoding, the error rate dropped by another order of magnitude.
In the future, the researchers would like to apply this technique in hardware by building a SOGRAND chip for quantum error correction. They are also interested in exploring its effectiveness with other types of quantum error correction codes.
Publication details
Lukas Rapp et al., Efficient soft-output guessing for enhanced quantum Tanner code decoding, Physical Review A (2026). DOI: 10.1103/hnds-fvry. On arXiv: arxiv.org/abs/2603.18318
This story is republished courtesy of MIT News (web.mit.edu/newsoffice/), a popular site that covers news about MIT research, innovation and teaching.
