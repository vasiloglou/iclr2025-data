# Poster 29025

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/29025

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi, I'm Makoto Shin from Sekana AI. Today, I'm presenting our work Tade. Large language models have shown remarkable capabilities, but they are simply too large for everyday devices. Small models can run on smartphones, but they lack performance. Knowledge Distation offers a solution by transferring knowledge from large teachers to compact students.
However, it faces two critical challenges. First, there is a capacity gap problem. When teacher models grow too large relative to students, performance actually declines. Bigger teachers don't always create better student. Second, there is a balancing challenge between mode averaging and crops.
Standard K divergences lead to over smooth distributions while reverse K codes to narrow focus. Neither effectively captures the teacher's knowledge. To address these challenges, we introduce Tate.
Unlike traditional methods that directly optimize towards a fixed teacher distribution, TE creates a dynamic bridge between student and teacher. We introduce an intermediate teacher that gradually evolves over time, starting close to the student's capabilities and progressively incorporating the teacher's knowledge.
The core of our method is interpretive distribution. We create an intermediate teacher by interpreting between student and teacher logits using a time-dependent parameter T. When T is small, the distribution resembles the student model. As T increases towards 1, it gradually incorporates more of the teacher's knowledge.
Building on this, we implement an adaptive update mechanism for parameter T. Instead of increasing T linearly, we adjust its growth based on learning progress. We accelerate when learning is rapid, we slow down when it becomes difficult. This ensures optimal knowledge transfer through our training.
Importantly, our theoretical analysis showed that trade avoids model collapse unlike safe distillation. In our experiments, trade consistently outperforms existing distillation methods across multiple teacher -student pairs on the MTBench. Importantly, we achieve these results without
The increasing computationally expensive on-policy approaches making training both more efficient and scalable. Our analysis shows that TATE effectively addresses both fundamental challenges. First, TATE consistently improves as teacher size increase, demonstrating its ability to bridge the capacity gap.
Second, Tate maintains a balanced probability distribution between mode averaging and crops, ensuring stable knowledge transfer. To conclude, Tate provides an effective solution to key challenges in knowledge distribution by dynamically bridging the gap between teacher and student models.
To validate its practical impact, we demonstrated TATE-ALM 1.5B and TATE -GAN 2B, which achieved state-of-the-art performance, highlighting its potential for real -world applications. Thank you.
