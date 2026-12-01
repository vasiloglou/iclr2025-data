# Poster 29773

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/29773

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi everyone, my name is Xinran Liu. On behalf of my collaborators, I'll be talking about our iClear 25 paper, Expected Slice Transport Plans.
I'll start with the incentives. The optimal transport problem, OT for short, seeks the most efficient way to transport a distribution of mass to another configuration while minimizing the total cost. One of the primary challenges in applying the OT framework to large-scale problems is its computational complexity. Various approaches have been developed to address this challenge, including the Slice-Wasserstein approach.
approaches. Despite the desirable computation efficiency, statistical and topological properties, the slice-voxel sign approaches do not provide a transport plan, limiting their applications to problems that require explicit coupling between measures, such as domain adaptation, texture mixing, and color transfer. In this paper, our goal is to construct an efficient transport plan using the slice-transport
transport framework and derive a metric in the space of finite discrete measures.
As a first step, we propose to first derive a one-dimensional transport plan from their slices along a univector theta and then lift it back to the original d-dimensional space to produce a transport plan between the measures. This figure shows the most common cases where the points are projected in a non-overlapping way and the correspondences between the two measures are preserved during the lifting procedure.
teacher. In the case where overlapping happens after projection, we define a way of splitting the mass among the points that overlapped. For example, X1 and X2 overlap in the direction of theta and X1 accounts for the two-thirds of the total projected mass whereas X2 accounts for the rest one-third. If X1 and X2 together should be moving 0.4 unit of mass to Y3,
Then X1 should be moving 0.4 times two-thirds, which is equal to 0.26 to Y3. And similarly, X2 should be moving 0.14 to Y3.
After the lifting procedure, the lifted transfer planes are aggregated over all direction data in the hypersphere SD minus 1 by taking the expectation over the distribution of data. Then this yields our proposed expected slice transport plan, EST for short.
Theoretically, we have proved the expected slice transport plan induces a metric in the space of finite discrete measures that can also characterize the weak star convergence in this space. In comparison to the baseline, our proposed EST is much faster, especially when applied to large scale data.
In implementations, we propose the temperature approach and choose a distribution of data by looking at the induced transport cost by each slice. The lower the induced cost is, the closer it is to the optimal plan, and we put more weight in this direction. The weights can be manipulated by the inverse temperature tau, and we provide analysis for the effect of tau in the plans.
ends. We also demonstrate the effectiveness of our proposed plan in classification tasks on the point cloud M-NIST 2D dataset and Mononette 4D dataset. We would like to highlight that EST can be computed efficiently without sacrificing much accuracies in these tasks.
So the takeaways from this paper are that we constructed an efficient transport plan using the slicing technique and it induces a rigorous metric in the space of finite discrete measures. With that, I would like to conclude this presentation and I'm looking forward to seeing you at the poster session.
