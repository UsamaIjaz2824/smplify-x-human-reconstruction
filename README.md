# SMPLify-X – 3D Human Body, Face & Hand Reconstruction

This project implements **SMPLify-X**, an optimization-based method for estimating a full 3D human body (including face and hands) from a single RGB image. The pipeline fits the **SMPL-X 3D parametric model** to detected 2D keypoints using robust optimization, producing a realistic, articulated 3D mesh.

---

## 🚀 Features

- 3D body reconstruction from a single image  
- Full **SMPL-X model**: body + hands + face expression  
- Optimization-based fitting for accurate results  
- Configurable through YAML config files  
- Visualization tools for rendering final meshes  
- Modular code structure for customization

---

## 📂 Project Structure

├── cfg_files/ # YAML configuration files
│ ├── fit_smpl.yaml
│ ├── fit_smplh.yaml
│ └── fit_smplx.yaml
│
├── images/
│ └── teaser_fig.png # Example visualization
│
├── smplifyx/ # Core implementation
│ ├── optimizers/ # Optimizer modules
│ ├── camera.py # Camera model
│ ├── cmd_parser.py # Command-line parser
│ ├── data_parser.py # Input handlers
│ ├── fit_single_frame.py # 1-image fitting pipeline
│ ├── fitting.py # Optimizer logic
│ ├── main.py # Main entry point
│ ├── mesh_viewer.py # OpenGL mesh viewer
│ ├── prior.py # Body priors & constraints
│ ├── render_pkl.py # Render .pkl results
│ ├── render_results.py # Save rendered outputs
│ └── utils.py # Helper functions
│
├── optional-requirements.txt
├── requirements.txt
└── README.md

---

## 🧠 How It Works

1. **Load Input Image**  
   User supplies an image with a person.

2. **Extract 2D Keypoints**  
   External keypoint detectors like OpenPose or Detectron2 must be used.

3. **Run Optimization**  
   The solver adjusts SMPL-X parameters to best match:
   - Body pose  
   - Finger pose  
   - Face expression  
   - Body shape  

4. **Generate Output**
   - 3D mesh (SMPL-X)  
   - Rendered images  
   - .pkl parameter files  

---

## 🔧 Installation

Install required packages:

```bash
pip install -r requirements.txt
### Fitting 
Run the following command to execute the code:
```Shell
python smplifyx/main.py --config cfg_files/fit_smplx.yaml 
    --data_folder DATA_FOLDER 
    --output_folder OUTPUT_FOLDER 
    --visualize="True/False"
    --model_folder MODEL_FOLDER
    --vposer_ckpt VPOSER_FOLDER
    --part_segm_fn smplx_parts_segm.pkl
```
where the `DATA_FOLDER` should contain two subfolders, *images*, where the
images are located, and *keypoints*, where the OpenPose output should be
stored.

### Different Body Models
 ```Shell
 python smplifyx/main.py --config cfg_files/fit_smpl.yaml 
    --data_folder DATA_FOLDER 
    --output_folder OUTPUT_FOLDER 
    --visualize="True/False"
    --model_folder MODEL_FOLDER
    --vposer_ckpt VPOSER_FOLDER
 ```
  * for SMPL+H:
 ```Shell
 python smplifyx/main.py --config cfg_files/fit_smplh.yaml 
    --data_folder DATA_FOLDER 
    --output_folder OUTPUT_FOLDER 
    --visualize="True/False"
    --model_folder MODEL_FOLDER
    --vposer_ckpt VPOSER_FOLDER
 ```
 
### Visualizing Results

To visualize the results produced by the method you can run the following script:
```Shell
python smplifyx/render_results.py --mesh_fns OUTPUT_MESH_FOLDER
```
where *OUTPUT_MESH_FOLDER* is the folder that contains the resulting meshes.

## Dependencies

Follow the installation instructions for each of the following before using the
fitting code.

1. PyTorch
2. SMPL-X
3. VPoser
4. Homogenus

### Optional Dependencies

1. PyTorch Mesh self-intersection
2. Trimesh
3. Pyrender

The code has been tested with Python 3.6, CUDA 10.0, CuDNN 7.3 and PyTorch 1.0 on Ubuntu 18.04. 


