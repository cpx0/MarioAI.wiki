## Reward 設計について

* **Demo without Exploration** 
  * [1. fix a custom reward func for coins and status](https://github.com/cpx0/MarioAI/commit/f6e9aca2ae623ab9e2590c60bcdddb6b1fa80c0d) では mario_net_10.chkpt(learned for 5,000,000steps) 時点でも開始直後から右に進みゴールに向かうという行動を取れている。
  * [2. fix custom reward func](https://github.com/cpx0/MarioAI/commit/dec53c55c79fe5116263a1083cfd4fba07ad85f4) では mario_net_10.chkpt(learned for 5,000,000steps) 時点で全く動かず (all 'NOOP') ゴールに向かうという行動を取れていない。

  デフォルトで用意されている Reward Function [_get_reward](https://github.com/Kautenja/gym-super-mario-bros/blob/master/gym_super_mario_bros/smb_env.py#L395-L397), [_x_reward, _time_penalty, _death_penalty](https://github.com/Kautenja/gym-super-mario-bros/blob/master/gym_super_mario_bros/smb_env.py#L322-L355) および Custom Reward Function x&y_stay_penalty では、マリオがゴールに到達するような学習はできていない、という結果を得られた。（status reward も用意しているが、ステージ 2-2 において status は変化できないので return 0 anytime）

  この結果を受けての現状の見解として、「Penalty の割合が多すぎる」 or 「メインタスク(ゴールに到達する)のみの Reward 設計よりも サブタスク(score, coins, etc.)への Reward も加えたほうがよい（Exploration のような役割を果たしている？）」などを原因と推測している。また、 y_stay_penalty を加えたときにマリオが動かない学習となってしまったので、いったん y 座標に対する reward を加えないこととする。

  [uvipen/Super-mario-bros-PPO-pytorch/src/env.py#L52-L86](https://github.com/uvipen/Super-mario-bros-PPO-pytorch/blob/ab4248d715346c6adc33c2157455e2b98c130bcc/src/env.py#L52-L86) と比較すると、そもそも Reward のスケールが小さすぎる可能性もあり。[karaage0703/mario-ai-challenge/issues/Stage 2-2 #6](https://github.com/karaage0703/mario-ai-challenge/issues/6) では exploration ありと見受けられるがステージ 2-2 をクリアされているので参考にしたい。

* 「action の選択肢のバランスが悪い（右 action 4つ、左 action 4つ、上 action 6つ、下 action 1つ(正確には 'NOOP' action 時の自由落下もある)）」こともランダム action から Reward の下 action の割合が低く、学習の傾向として上 action を取りやすくなってしまうと推測している。



