命令的执行
```python
 python3 main.py --config=smpe_competitive --env-config=gymma with env_args.key="mpe:SimpleAdversary-v0" env_args.time_limit=25
 python3 main.py --config=smpe_mpe --env-config=gymma with env_args.key="mpe:SimpleAdversary-v0" env_args.time_limit=25

nohup  python3 main.py --config=smpe_mpe --env-config=gymma with env_args.key="mpe:SimpleAdversary-v0" env_args.time_limit=25 > train.log 2>&1 &


python3 main.py --config=smpe_mpe --env-config=gymma with env_args.time_limit=100 env_args.key="mpe:SimpleSpread-v0" env_args.num_agents=5

python3 main.py --config=smpe_mpe --env-config=gymma with env_args.time_limit=50 env_args.key="mpe:SimpleSpread-v0" env_args.num_agents=3 seed=2
python3 main.py --config=smpe_mpe --env-config=gymma with env_args.time_limit=25 env_args.key="mpe:SimpleSpread-v0" env_args.num_agents=8 seed=6
python3 main.py --config=smpe_mpe --env-config=gymma with env_args.time_limit=50 env_args.key="mpe:SimpleSpread-v0" env_args.num_agents=4 seed=2



python3 main.py --config=smpe_mpe --env-config=gymma with env_args.key="mpe:SimpleSpread-v0" env_args.num_agents=8 seed=28

nohup  python3 main.py --config=smpe_lbf --env-config=gymma with env_args.time_limit=50 env_args.key="Foraging-5s-12x12-4p-3f-coop-v2" > train.log 2>&1 &


python3 main.py --config=smpe_lbf --env-config=gymma with env_args.time_limit=50 env_args.key="Foraging-12x12-4p-3f-coop-v2"


python3 main.py --config=maa2c --env-config=gymma with env_args.time_limit=50 env_args.key="lbforaging:Foraging-8x8-2p-3f-v2"
```
# use_belief_intrinsic
python3 main.py --config=smpe_smac --env-config=sc2 with   name="add_belief_intrinstic" seed=31


python3 main.py --config=smpe_mpe --env-config=gymma with  env_args.key="mpe:SimpleSpread-v0" env_args.num_agents=4 seed=3 name="add_belief_intrinstic"

python3 main.py --config=smpe_mpe --env-config=gymma with  env_args.key="mpe:SimpleSpread-v0" env_args.num_agents=5 name="add_belief_intrinstic"  seed=3





## 消融
```
python3 main.py --config=smpe_smac --env-config=sc2 with seed=27 disable_belief=True name="Ablation_NoBelief"
python3 main.py --config=smpe_smac --env-config=sc2 with use_w_critic=False name="Ablation_NoDualCritic" seed=39
python3 main.py --config=smpe_smac --env-config=sc2 with use_belief_in_filter=False name="Ablation_NoBelief_in_filter" seed=39



python3 main.py --config=smpe_mpe --env-config=gymma with env_args.time_limit=50 env_args.key="mpe:SimpleSpread-v0" env_args.num_agents=4  name="Ablation_NoDualCritic" seed=2 
python3 main.py --config=smpe_mpe --env-config=gymma with env_args.time_limit=50 env_args.key="mpe:SimpleSpread-v0" env_args.num_agents=4  name="Ablation_NoBelief" seed=2 
python3 main.py --config=smpe_mpe --env-config=gymma with env_args.time_limit=50 env_args.key="mpe:SimpleSpread-v0" env_args.num_agents=4  name="belief_smpe" seed=2 
```



## 纯evaluate；

### 4m_vs_3m

```
<!-- attack : policy_adv -->

python main.py --config=a2r_smac --env-config=sc2 with name="policy_adv_saber" evaluate=True use_tta=True disable_belief=False checkpoint_path="/home/waq/robust_marl/results/a2r_smpe/models/add_belief_intrinstic_seed13_4m_vs_3m_2026-03-02 16:19:41.956021/"  seed=7 

# SABER no_vae_tta_add_instrinc_smpe  attack：random

python main.py --config=a2r_smac --env-config=sc2 with name="no_vae_tta_instrinc_smpe" seed=7 evaluate=True use_tta=True disable_belief=False checkpoint_path="/home/waq/robust_marl/results/a2r_smpe/models/add_belief_intrinstic_seed13_4m_vs_3m_2026-03-02 16:19:41.956021/" 

# SABER tta_add_instrinc_smpe  attack：random

python main.py --config=a2r_smac --env-config=sc2 with name="tta_instrinc_smpe" seed=7 evaluate=True use_tta=True disable_belief=False checkpoint_path="/home/waq/robust_marl/results/a2r_smpe/models/add_belief_intrinstic_seed13_4m_vs_3m_2026-03-02 16:19:41.956021/" 

<!-- TVSM -->
/home/waq/robust_marl/results/belief_smpe/models/smpe_seed9_4m_vs_3m_2026-02-08 21:27:56.130732/
<!-- TVSM - policy_adv  -->
python main.py --config=a2r_smac --env-config=sc2 with name="policy_adv_DBCF" test_attack_start_ratio=0 test_attack_type="policy_adv" test_total_steps=8000    evaluate=True use_tta=False disable_belief=False  use_belief_in_filter=True  use_am_filter=True checkpoint_path="/home/waq/robust_marl/results/belief_smpe/models/smpe_seed9_4m_vs_3m_2026-02-08 21:27:56.130732/" seed=7
<!-- TVSM - 00D  -->
python main.py --config=a2r_smac --env-config=sc2 with name="OOD_DBCF" test_attack_start_ratio=0 test_attack_type="random"   evaluate=True use_tta=False disable_belief=False  use_belief_in_filter=True  use_am_filter=True checkpoint_path="/home/waq/robust_marl/results/belief_smpe/models/smpe_seed9_4m_vs_3m_2026-02-08 21:27:56.130732/" seed=7


<!-- TVSM-ASM -->
python main.py --config=a2r_smac --env-config=sc2 with name="TVSM-ASM"  evaluate=True use_tta=False disable_belief=False use_belief_in_filter=True  checkpoint_path="/home/waq/robust_marl/results/a2r_smpe/models/add_belief_intrinstic_seed13_4m_vs_3m_2026-03-02 16:19:41.956021/"   seed=5


# tta_smpe
python main.py --config=a2r_smac --env-config=sc2 with name="no_vae_tta_smpe" seed=17 evaluate=True  use_tta=True disable_belief=False checkpoint_path="/home/waq/robust_marl/results/belief_smpe/models/smpe_seed9_4m_vs_3m_2026-02-08 21:27:56.130732/"


# BSM belief_smpe
python main.py --config=a2r_smac --env-config=sc2 with name="b_smpe_bsm" seed=5 evaluate=True use_tta=False  disable_belief=False checkpoint_path="/home/waq/robust_marl/results/belief_smpe/models/smpe_seed9_4m_vs_3m_2026-02-08 21:27:56.130732/"



# smpe2
python main.py --config=a2r_smac --env-config=sc2 with name="smpe2" seed=3 evaluate=True use_tta=False disable_belief=True checkpoint_path="/home/waq/robust_marl/results/belief_smpe/models/Ablation_NoBelief_seed27_4m_vs_3m_2026-02-15 10:30:29.492678/"

# smpe2 
python main.py --config=a2r_smac --env-config=sc2 with name="attack_smpe2" seed=3 evaluate=True checkpoint_path=" /home/waq/robust_marl/results/belief_smpe/models/smpe_seed18_4m_vs_3m_2026-02-15 10:36:11.558939/"

<!-- policy_adv -->
python main.py --config=a2r_smac --env-config=sc2 with name="policy_adv_attack_smpe2"  evaluate=True use_tta=False test_attack_start_ratio=0.4  test_attack_type="policy_adv"  checkpoint_path=" /home/waq/robust_marl/results/belief_smpe/models/smpe_seed18_4m_vs_3m_2026-02-15 10:36:11.558939/" seed=3

# smpe2 
python main.py --config=a2r_smac --env-config=sc2  with name="smpe2" evaluate=True use_tta=False disable_belief=True seed=79 checkpoint_path="/home/waq/robust_marl/results/belief_smpe/models/Ablation_NoBelief_seed7_4m_vs_3m_2026-02-15 10:31:46.928839/"

```


# 7m_vs_6m
```
<!-- policy_adv TVSM -->
python main.py --config=a2r_smac --env-config=sc2 with name="policy_adv_TVSM" evaluate=True test_attack_start_ratio=0  test_attack_type="policy_adv" use_tta=False use_am_filter=True disable_belief=False use_belief_in_filter=True   checkpoint_path="/home/waq/robust_marl/results/a2r_smpe/models/add_belief_intrinstic_seed13_7m_vs_6m_2026-03-03 12:07:51.528046/" seed=53 


<!-- dect-TVSM -->
python main.py --config=a2r_smac --env-config=sc2 with name="dect_TVSM" evaluate=True test_attack_start_ratio=0.4 use_tta=False use_am_filter=True disable_belief=False use_belief_in_filter=True   checkpoint_path="/home/waq/robust_marl/results/a2r_smpe/models/add_belief_intrinstic_seed13_7m_vs_6m_2026-03-03 12:07:51.528046/" seed=53 

<!-- TVSM-ASM -->
python main.py --config=a2r_smac --env-config=sc2 with name="TVSM-ASM" evaluate=True use_tta=False disable_belief=False use_belief_in_filter=True   checkpoint_path="/home/waq/robust_marl/results/a2r_smpe/models/add_belief_intrinstic_seed13_7m_vs_6m_2026-03-03 12:07:51.528046/" seed=53 

<!-- SABER -->

<!-- policy_adv_SABER -->
python main.py --config=a2r_smac --env-config=sc2 with name="policy_adv_SABER" evaluate=True use_tta=True   use_am_filter=True disable_belief=False use_belief_in_filter=True  test_attack_start_ratio=0  test_attack_type="policy_adv"   checkpoint_path="/home/waq/robust_marl/results/a2r_smpe/models/add_belief_intrinstic_seed13_7m_vs_6m_2026-03-03 12:07:51.528046/" seed=53 


python main.py --config=a2r_smac --env-config=sc2 with name="SABER" evaluate=True use_tta=True disable_belief=False use_belief_in_filter=True   checkpoint_path="/home/waq/robust_marl/results/a2r_smpe/models/add_belief_intrinstic_seed13_7m_vs_6m_2026-03-03 12:07:51.528046/" seed=53 

python main.py --config=a2r_smac --env-config=sc2 with name="SABER" evaluate=True use_tta=True disable_belief=False use_belief_in_filter=False   checkpoint_path="/home/waq/robust_marl/results/a2r_smpe/models/add_belief_intrinstic_seed3_7m_vs_6m_2026-03-04 12:16:57.432603/" seed=53 


python main.py --config=a2r_smac --env-config=sc2 with name="no_vae_tta_smpe" seed=17 evaluate=True use_tta=True checkpoint_path="/home/waq/robust_marl/results/belief_smpe/models/smpe_seed27_7m_vs_6m_2026-02-01 19:26:25.967846/"

python main.py --config=a2r_smac --env-config=sc2 with name="b_smpe" seed=3 evaluate=True use_tta=False checkpoint_path="/home/waq/robust_marl/results/belief_smpe/models/smpe_seed27_7m_vs_6m_2026-02-01 19:26:25.967846/"

# smpe2
<!-- policy_adv_smpe2 -->
python main.py --config=a2r_smac --env-config=sc2 with name="policy_adv_smpe2" evaluate=True use_tta=False use_am_filter=True disable_belief=False use_belief_in_filter=True test_total_steps=6000  test_attack_start_ratio=0  test_attack_type="policy_adv"   checkpoint_path="/home/waq/robust_marl/results/belief_smpe/models/smpe_seed13_7m_vs_6m_2026-02-19 09:35:22.667358/" seed=2

python main.py --config=a2r_smac --env-config=sc2 with name="smpe2" evaluate=True use_tta=False disable_belief=True seed=53 checkpoint_path="/home/waq/robust_marl/results/belief_smpe/models/smpe_seed13_7m_vs_6m_2026-02-19 09:35:22.667358/"

```






# mpe 
```

<!-- nums= 4 saber  -->
<!-- /home/waq/robust_marl/results/a2r_smpe/models/smpe_seed2_mpe:SimpleSpread-v0_2026-03-05 17:30:17.815421/ -->
python3 main.py --config=a2r_mpe --env-config=gymma with env_args.time_limit=50 env_args.key="mpe:SimpleSpread-v0"  name="saber"  evaluate=True use_tta=True disable_belief=False seed=9  checkpoint_path="/home/waq/robust_marl/results/a2r_smpe/models/smpe_seed2_mpe:SimpleSpread-v0_2026-03-05 17:30:17.815421/"


python3 main.py --config=a2r_mpe --env-config=gymma with env_args.time_limit=50 env_args.key="mpe:SimpleSpread-v0" env_args.num_agents=3  name="b_smpe"  evaluate=True use_tta=False disable_belief=False seed=9  checkpoint_path="/home/waq/robust_marl/results/belief_smpe/models/belief_smpe2_3_seed5_mpe:SimpleSpread-v0_2026-02-21 16:34:41.041067/"

python3 main.py --config=a2r_mpe --env-config=gymma with env_args.time_limit=50 env_args.key="mpe:SimpleSpread-v0" env_args.num_agents=3  name="tta_belief"  evaluate=True use_tta=True disable_belief=False seed=12 checkpoint_path="/home/waq/robust_marl/results/belief_smpe/models/belief_smpe2_3_seed5_mpe:SimpleSpread-v0_2026-02-21 16:34:41.041067/"



python3 main.py --config=a2r_mpe --env-config=gymma with env_args.time_limit=50 env_args.key="mpe:SimpleSpread-v0" env_args.num_agents=3  name="smpe2"  evaluate=True use_tta=False disable_belief=True seed=23  checkpoint_path="/home/waq/robust_marl/results/belief_smpe/models/smpe2_nums_3_seed7_mpe:SimpleSpread-v0_2026-02-19 23:01:19.219378/"

# nums = 4  bsmpe
python3 main.py --config=a2r_mpe --env-config=gymma with env_args.time_limit=50 env_args.key="mpe:SimpleSpread-v0" env_args.num_agents=4  name="b_smpe"  evaluate=True use_tta=False seed=3  checkpoint_path="/home/waq/robust_marl/results/belief_smpe/models/smpe_seed27_mpe:SimpleSpread-v0_2026-01-28 12:50:36.798953/"

python3 main.py --config=a2r_mpe --env-config=gymma with env_args.time_limit=50 env_args.key="mpe:SimpleSpread-v0" env_args.num_agents=4  name="tta_belief"  evaluate=True use_tta=True  disable_belief=False seed=12 checkpoint_path="/home/waq/robust_marl/results/belief_smpe/models/smpe_seed5_mpe:SimpleSpread-v0_2026-01-26 13:42:13.636516/"

export PYTHONPATH=/home/waq/robust_marl/B_SMPE_Pro/A2R_SMPE/src:$PYTHONPATH
python3 main.py --config=a2r_mpe --env-config=gymma with env_args.time_limit=50 env_args.key="mpe:SimpleSpread-v0"   name="tta_belief"  evaluate=True use_tta=True seed=12 checkpoint_path="/home/waq/robust_marl/results/belief_smpe/models/smpe_seed16_mpe:SimpleSpread-v0_2026-02-06 11:11:10.546042/"


# nums = 5
# python3 main.py --config=a2r_mpe --env-config=gymma with env_args.time_limit=49 env_args.key="mpe:SimpleSpread-v0" env_args.num_agents=5  name="tta_belief"  evaluate=True use_tta=True disable_belief=False seed=12 checkpoint_path="/home/waq/robust_marl/results/belief_smpe/models/belief_smpe2_5_seed15_mpe:SimpleSpread-v0_2026-02-20 10:22:51.672554/"

<!-- no_tta_belief -->
python3 main.py --config=a2r_mpe --env-config=gymma with   env_args.key="mpe:SimpleSpread-v0" env_args.num_agents=5  name="no_tta_belief"  evaluate=True use_tta=False disable_belief=False seed=12 checkpoint_path="/home/waq/robust_marl/results/belief_smpe/models/belief_smpe2_5_seed15_mpe:SimpleSpread-v0_2026-02-20 10:22:51.672554/"

<!-- add_vae -->
python3 main.py --config=a2r_mpe --env-config=gymma with   env_args.key="mpe:SimpleSpread-v0" env_args.num_agents=5  name="add_vae_belief"  evaluate=True use_tta=True disable_belief=False checkpoint_path="/home/waq/robust_marl/results/belief_smpe/models/belief_smpe2_5_seed15_mpe:SimpleSpread-v0_2026-02-20 10:22:51.672554/"  seed=12 



```


 
# SABER
python3 main.py --config=smpe_mpe --env-config=gymma with  env_args.key="mpe:SimpleSpread-v0" env_args.num_agents=4    name="saber_nums_4" seed=2 

python3 main.py --config=smpe_mpe --env-config=gymma with  env_args.key="mpe:SimpleSpread-v0" env_args.num_agents=3    name="saber_nums_3"    seed=2 

<!-- belief_count_intrinsic -->
python3 main.py --config=smpe_mpe --env-config=gymma with  env_args.key="mpe:SimpleSpread-v0" env_args.num_agents=5    name="belief_count_intrinsic_nums_5"    seed=2  

python3 main.py --config=smpe_mpe --env-config=gymma with  env_args.key="mpe:SimpleSpread-v0" env_args.num_agents=3    name="belief_count_intrinsic_nums_3"    seed=2  

python3 main.py --config=smpe_smac --env-config=sc2 with  name="belief_count_intrinsic_smac" seed=27



- beilief_filter分支的目标：改完VAE和Filter的实现
- beilief_smpe_version_one分支的目标：在有比较好的代码下，继续跑完lbf 和 rware环境