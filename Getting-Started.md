<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Getting Started</h1>
<h2>Requirements</h2>
<p>Python 3.10+ and the packages in <code>requirements.txt</code> (pygame, gymnasium, stable-baselines3, torch, numpy, tensorboard, scikit-learn, joblib).</p>
<h2>Install</h2>
<pre><code class="language-bash">git clone https://github.com/Flap-IO/FlapIO.git
cd FlapIO
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
</code></pre>
<h2>Run</h2>
<p>Always run from the repository root.</p>

Goal | Command
-- | --
Play yourself | python play.py
Train PPO | python train.py --timesteps 1000000
PPO smoke test | python train.py --dummy-env --timesteps 20000
TensorBoard | tensorboard --logdir ./logs
Train supervised agent | python supervised_learning.py train
Evaluate supervised agent | python supervised_learning.py evaluate
Watch supervised agent | python supervised_learning.py play


<h2>Controls (play.py)</h2>
<p>SPACE or mouse click = flap, R = restart, ESC = quit.</p>
<h2>Troubleshooting</h2>
<ul>
<li><strong><code>ModuleNotFoundError: game</code> / <code>env</code></strong>: you are not in the repo root, or the <code>__init__.py</code> files are missing from <code>game/</code> and <code>env/</code>.</li>
<li><strong>Window does not open on a server</strong>: run headless, or set <code>SDL_VIDEODRIVER=dummy</code> for tests.</li>
<li><strong>Old <code>game.py</code> still present</strong>: delete it. It clashes with the <code>game/</code> package.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>