## Variational Autoencoder (VAE) / Recurrent Neural Network (RNN) / Controller

<a href="https://ccastellanos.com/wp-content/uploads/2021/11/BM_2021-07-01.gif" target="_blank"><img src="https://ccastellanos.com/wp-content/uploads/2021/11/BM_2021-07-01_sm.gif" width="128" height="128" alt="time-lapse" /></a>

The dataset used by the VAE is simply the time-lapse images, while the controller model also includes actions: the attractant/repellent used and the amount, concentration and location on the plate where it was dropped. As shown below, each action has its own id, which corresponds to a particular combination of these elements. The RNN (or more specifically MDN-RNN) also requires controller actions. The tables below show the format of the overall composite dataset used to train the controller and the RNN.

Time-lapse image of growth used to train VAE
<div style="padding:100% 0 0 0;position:relative;"><iframe src="https://player.vimeo.com/video/650900994?h=e8b41b6e9c&amp;badge=0&amp;autopause=0&amp;player_id=0&amp;app_id=58479" frameborder="0" allow="autoplay; fullscreen; picture-in-picture" allowfullscreen style="position:absolute;top:0;left:0;width:100%;height:100%;" title="BM_2021-07-01"></iframe></div><script src="https://player.vimeo.com/api/player.js"></script>

Main Dataset Table
|  ID |  TIMESTAMP |  IMAGE (z-vector) |  ACTION ID (from actions table) |
|---|:---:|---:|---:|
|  |  |  |  |

Actions Table
|  ID |  ATTRACTANT/REPELLENT ID (from attractants/repellents table) |  LOCATION ID |
|---|:---:|---:|
|  |  |  |

Attractants/Repellents Table
|  ID |  ATTRACTANT/REPELLENT |  AMOUNT | CONCENTRATION |
|---|:---:|---:|---:|
|  |  |  |  |
