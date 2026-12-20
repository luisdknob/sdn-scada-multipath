# Capitalizing on SDN-Based SCADA Systems: An Anti-Eavesdropping Case-Study

This repository contains the POX multipath controller and Mininet topology for the paper published at IM 2015. The paper evaluates how rotating routes affects the share of a substation's traffic visible from a single link near the master station.

Eduardo Germano da Silva, Luis Augusto Dias Knob, Juliano Araujo Wickboldt, Luciano Paschoal Gaspary, Lisandro Zambenedetti Granville, and Alberto Schaeffer-Filho (2015). *Capitalizing on SDN-Based SCADA Systems: An Anti-Eavesdropping Case-Study*. IFIP/IEEE International Symposium on Integrated Network Management. [Paper](https://doi.org/10.1109/INM.2015.7140289)

[IM 2015 project page and reproduction guide](https://luisdknob.github.io/projects/OS-AI/im-2015-scada/).

## Release Note

> [!NOTE]
> This post-publication release is part of an ongoing effort to improve the reproducibility and verifiability of my research. For this paper, I am making the source code and experimental configurations publicly available. I plan to gradually release artifacts from more of my research projects over time.
>
> Some files needed to rerun the experiments were unavailable. I used GPT-6.2 Sol to help reconstruct the experiment runner, the ten-host Mininet scenario, and a synthetic Modbus/TCP workload on the `reproduction` branch. I also used it to adapt Mininet to work with the interface names reported by newer Linux kernels.

## Source and Scenario

- [POX controller](code/graphcontrol.py)
- [Mininet topology and configuration](code/topo-mesh.py)
- The [original source ZIP](archive/im2015-original-source.zip) preserves the source bytes and the modification times recorded on the surviving copies. [Checksums](MANIFEST.sha256)

The `reproduction` branch contains a runnable scenario based on the paper and instructions for generating fresh results.

## Citation

```bibtex
@inproceedings{silva2015capitalizing,
  author    = {da Silva, Eduardo Germano and Dias Knob, Luis Augusto and Wickboldt, Juliano Araujo and Gaspary, Luciano Paschoal and Granville, Lisandro Zambenedetti and Schaeffer-Filho, Alberto},
  title     = {Capitalizing on {SDN}-Based {SCADA} Systems: An Anti-Eavesdropping Case-Study},
  booktitle = {2015 IFIP/IEEE International Symposium on Integrated Network Management (IM)},
  year      = {2015},
  pages     = {165--173},
  doi       = {10.1109/INM.2015.7140289}
}
```

## Related Artifacts

Other reproducibility packages from this research line:

- [fluidc-registry-placement](https://github.com/luisdknob/fluidc-registry-placement): IC2E 2021, community-based placement of container registries on edge networks.
- [infrastructure-aware-edge-scheduling](https://github.com/luisdknob/infrastructure-aware-edge-scheduling): ISCC 2021, Infrastructure Aware container scheduling for edge computing.
- [dlsla-edge-scheduling](https://github.com/luisdknob/dlsla-edge-scheduling): UCC 2021, a multi-objective genetic scheduler for deployment latency SLAs.

## License

The code is released under the [Apache License 2.0](LICENSE). See [NOTICE](NOTICE).
