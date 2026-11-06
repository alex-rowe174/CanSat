# CanSat for the UK CanSat Competition 2026-27
## Overview 
### This is TKA's Orbital's programming repository
Which may or may not be submitted alongside the PDR, CDR, FDR I don't know as it has our names tied to it which is a big nono in the rules soooo.  
I decided to evaporate the other repo and only have one as i made two without understanding both github and how development would work on the pi pico. As of now the repo is very bare bones as we have not finalised the core language yet and everything depends on that. So for that reason I have left it intentionally ambiguous as to fit any structure and will work on the Docs as the hardware is somewhat finalised.  

repo layout: (some folders are not included yet because I am a clown but they are written down here)  
cansat/  
├── flight/            # code that runs on the CanSat Pico  
│   ├── code.py  
│   └── lib/           # contains the libraries for the modules  
├── ground_station/    # code for the receiving Pico and GUI  
├── tests/             # scripts that test one module each  
├── docs/              # wiring diagram, pin table, PDR notes  
└── README.md        

## Part list
The part list can be found [here](https://docs.google.com/spreadsheets/d/1fmi5YQzSYtQBcR9bM0utwFKDUaHqM_v9Lo2z1Qys7S8/edit?gid=943090944#gid=943090944)  
The pin out for everything is detailed in its own file [wiring.md](docs/wiring.md)

## Logic 
I have made some flowcharts to model the logic of the can during flight feal free to edit them how you want.
1. [prelaunch](https://mermaid.live/edit#pako:eNqFVVFv4jgQ_isj78udZCpCgEIebkUJtLR0lwKrW91xDyYZk4jERo5zbbfqf7-JIVy4SrcoD9ie75tvvhknbyzSMbKAyUw_R4kwFtbhxmwU0G_0y58bttDPaECrDfvrV2i1foMb2pyp1MIqhEiYGISKITIoLEKmdzLNkGJrjhuHGb9tWB2u95837L0-H9M5KO2ivhPzeDlbz8ajOUxH3-brAOaT0CUg5isINYVaECZvZHAMr1g4ivAsbjGDXMdlhgWR6KUAI-JUc9gKo3O0aBoUocNOauy30XJ9Agdwu1iBsOC14e4HB5GarTYKq2PMGhQTR7GqKWad8ZlhnaDJP-RcOcCUACvMZMtiYQFFlJxgkCqwpalshxoydZBb8nJsUptGIqtL_I-pt01TLzZrn-6IZKReKUi1oppMijKzTZ67JmRGUn8XRgVVLyC1HGQmiqTqEIcCqUfOYXimmFTtGqXeNeTc15uz49KRkmFSG2e1TF84PKc2AZvmqEvb4Ll3kAeSPk1fYIuEwTqsKfuhKXvuWhJTgTSfxE6jfJTs1DbYHxoqH6tJ1MqmqsSjGqVblbyPxc0d4AsBRn-jETuEndEluXEwWBQlKRQFDV2BWaqQwx7xAOUhFsS9q7QcRNxgezyy1csvbvm1alZGNyx-hSTdJe5CSJER4-4zSbJRElNLKB_aam5kRkG2YcjXpiGL6lZPFE0jhFhEqCwUlsypLvgF4OTFE4Uvq9wBxTkN9Z089vuoK6diqfhGKU8OvayyjUyOcQDokuaCJGZaHyqpC4OtTJQqSur0NTyi4SpClEAp6J2SBZ-wi7EUvLBG7zH45Mme3Eoe6UwbWvU77U70Aaz3J3AspY_dM7iDg20XfwKumn2CSynbkTzDo-FAtLc_gVf3qoZv4yiO_oV7_tb_Pzjc8JBP-JTf8xUZcHk25098yRdU2-X-jD86yZe7350OxtnOpDELaGwK5CynV5Ko1uytCt4wm2BO3Qvor8G4fGnFwuxbTuGGbdQ7ERyE-kPrnAXWlERBU75LzoRupDFMxc6I_Lxr6LWAZkz3wbLg2u8PHQsL3tgLC_xh92rYvva962t6ep7P2SsLWoPulddp-37P87q9Yd_rv3P2w-X1rvxuz-t2--1Bp9MeVGwYp1abx-M3zH3K3v8BqrAajw)
2. 

I'm just as new to github as anyone else is (probably) so just as I am doing can others attempt to learn how to use it as this will be a large boost to productivity in the future. 
