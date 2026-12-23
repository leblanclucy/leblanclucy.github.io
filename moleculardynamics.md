---
layout: default
title: MD, or How to Simulate Molecular Trajectories
---

  Using Newtonian physics to calculate the trajectories of all atoms in a system over time.
  <i>J Phys Chem B.</i> 2024 Jan 11;128(1):109-116. doi: 10.1021/acs.jpcb.3c06662.
  <p><h3 id="header-3">Installing OpenMM</h3><p>
    I recommend using Conda to create an environment for OpenMM. Dependencies and version mismatches can be tricky. There are several ways to install Conda, but I usually use <a href="https://conda-forge.org/download/">Miniforge</a>. Then, to make an environment using Conda, in Bash:
    <pre><code>conda create -n openmm -c conda-forge python openmm jupyterlab ipykernel parmed pdbfixer pdb2pqr</code></pre>
    Then, to test whether OpenMM works and print the version, also in Bash:
    <pre><code>python -m openmm.testInstallation</code></pre>
    To check your GPU:
    <pre><code>nvidia-smi</code></pre> or <pre><code>amd-smi</code></pre>
    If OpenMM cannot connect to your GPU, you may have to update CUDA (or ROCm) or update GPU drivers.
  <p><h3 id="header-3">Preparing Proteins</h3><p>
    Many options exist, for example, using AlphaFold2 via <a href="https://github.com/sokrypton/ColabFold">ColabFold</a> or even installing it locally via pixi with Bash:
    <pre><code>curl -fsSL https://pixi.sh/install.sh | sh
git clone https://github.com/YoshitakaMo/localcolabfold.git
cd localcolabfold
pixi install && pixi run setup
export PATH="/path/to/localcolabfold/.pixi/envs/default/bin:$PATH"
colabfold_batch protein.fasta output_folder/ --templates --num-recycle 12 --num-seeds 4 --amber --num-relax 5 --use-gpu-relax</code></pre>
    Alternatively you can download the protein of interest from a crystal structure, excluding any other molecules, in Bash then in Python:
    <pre><code>wget -q https://files.rcsb.org/download/code.pdb
<n></n>
from pdbfixer import PDBFixer
from openmm.app import PDBFile
fixer = PDBFixer(filename='code.pdb')
fixer.removeHeterogens(keepWater=False)
fixer.findMissingResidues()
fixer.findNonstandardResidues()
fixer.replaceNonstandardResidues()
fixer.findMissingAtoms()
fixer.addMissingAtoms()
with open('code-clean.pdb', 'w') as f:
    PDBFile.writeFile(fixer.topology, fixer.positions, f, keepIds = True)</code></pre>
    Lastly, protonating at the pH you're interested in using propka:
    <pre><code>import os
import sys
os.system("pdb2pqr --ff=AMBER --titration-state-method=propka --with-ph=7.0 protein-clean.pdb --ffout=AMBER protein_pH7.pdb")</code></pre>
  <p><h3 id="header-3">Preparing Ligands</h3><p>
    For ligands, you have many options. Common ligands can be found on <a href="https://www.rcsb.org/">PDB</a>. Carbohydrates can be retrieved from <a href="https://glycam.org/">GLYCAM-Web</a>. For small molecules, if you know their SMILES (can be found on <a href="https://pubchem.ncbi.nlm.nih.gov/">PubChem</a>), you can protonate, create 3D coordinates, and energy minimize to get a reasonable starting 3D conformation using Dimorphite_DL and RDKit in Python:
    <pre><code>from dimorphite_dl import protonate_smiles
smi = "SMILES here"
protonated_smiles = protonate_smiles(smi, ph_min=7.4, ph_max=7.4)
print(protonated_smiles)

from rdkit import Chem
from rdkit.Chem import AllChem

smi = "SMILES of top protonated form above"
molec = Chem.AddHs(Chem.MolFromSmiles(smi))

params = AllChem.ETKDGv3()
params.randomSeed = 13
status = AllChem.EmbedMolecule(molec, params)
AllChem.MMFFOptimizeMolecule(molec, maxIters=5000)
Chem.MolToMolFile(molec, "NADP.sdf")</code></pre>
  If you use an organic small molecule as a ligand (and it doesn't fall under the included <a href="https://ambermd.org/AmberModels.php">AMBER forcefields</a> which cover protein, DNA, RNA, carbohydrates etc), you need to parametrize it manually, and the easiest way I found was using GAFF. This goes in the OpenMM build file. It makes a cache .json file so that you don't have to regenerate the force field for each ligand every time you run a new replicate:
    <pre><code>import openmmforcefields
  from openmmforcefields.generators import GAFFTemplateGenerator
  gaff_generator = GAFFTemplateGenerator(molecules=[a_lig1, b_lig1, a_lig2], forcefield="gaff-2.2.20", cache="ligands_lig1-zinc.json")
  forcefield.registerTemplateGenerator(gaff_generator.generator)</code></pre>
  <p><h3 id="header-3">References for Further Reading</h3></p>
Eastman P, Galvelis R, Peláez RP, Abreu CRA, Farr SE, Gallicchio E, Gorenko A, Henry MM, Hu F, Huang J, Krämer A, Michel J, Mitchell JA, Pande VS, Rodrigues JP, Rodriguez-Guerra J, Simmonett AC, Singh S, Swails J, Turner P, Wang Y, Zhang I, Chodera JD, De Fabritiis G, Markland TE. OpenMM 8: Molecular Dynamics Simulation with Machine Learning Potentials. <i>J Phys Chem B. 2024</i> Jan 11;128(1):109-116. doi: 10.1021/acs.jpcb.3c06662.
