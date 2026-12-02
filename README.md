# fast_2D_projection
A website that can do real time theoretical EM 2D projections from an uploaded pdb or cif file. Just open the page in your own browser! **Let me know what other features you would like to use!**

**No installation. No server. No build step.**

1. Click and open the website [fast_2D_projection](https://haoyuewang27.github.io/fast_2D_projection/) (Thanks to Daniel for the website deployment setup!)

2. Drag and drop a `.pdb` or `.cif` / `.mmcif` file onto the window, or click **Load PDB**

**Load, drag, and view**

<img src="https://github.com/user-attachments/assets/9d3c4371-48e1-4945-bbb5-d40a083c9613" width="500"/>

**Hide and show chains and ligands**

<img src="https://github.com/user-attachments/assets/969c2d00-a66f-41ec-8ca5-bcf6d5a9ea68" width="500"/>

## Trick for imaging
**Only image protein backbone for better visualization of secondary structrues**

## Notes
For a deployed static website (like this one!), the page loads into your browser cache and runs locally on your computer. **Your uploaded PDB file is never sent anywhere — it's just as safe as downloading and opening it locally**. But if you prefer to download your own copy of the html file permanently: 
(1) Download [`Fast_2D_Projection_Visualization_v1.0.html`](https://github.com/haoyuewang27/fast_2D_projection/blob/main/Fast_2D_Projection_Visualization_v1.0.html)
(2) Double click it and it should open in any modern browser (Chrome, Safari, ...)

## Physics

**I finally checked it!.** ChatGPT helped.

The electron scattering factor of each atom is parameterized as a sum of 5 Gaussians using Peng 1996 tabulated coefficients (assumed neutral charge):

$$
f(s) = \sum_i a_i \exp(-b_i s^2)
$$

where $s = \frac{\sin\theta}{\lambda}$ ($\text{Å}^{-1}$) is the scattering parameter, and $a_i$ (Å) and $b_i$ (Å²) are element-specific coefficients fit to electron diffraction data.

The 2D projected density per atom is obtained analytically from the inverse Fourier transform of each electron scattering factor.


**Reference:** Peng et al (1996) *Acta Crystallogr A Found Crystallog* 52:257–276, Table 1.

## Development

Initially developed from vibe coding with Claude, later modified by me with assistance from ChatGPT.

## License

MIT License
