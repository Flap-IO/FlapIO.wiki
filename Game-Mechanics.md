<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Game Mechanics</h1>
<p>All values live in <code>settings.py</code>.</p>

Setting | Value | Meaning
-- | -- | --
SCREEN_WIDTH x SCREEN_HEIGHT | 400 x 600 | window size
FPS | 60 | render speed
GRAVITY | 0.5 | downward acceleration per frame
FLAP_STRENGTH | -8 | velocity set on flap (negative = up)
BIRD_SIZE | 30 | bird is a 30x30 square
BIRD_START_X | 50 | bird's fixed horizontal position
PIPE_WIDTH | 70 | pipe width
PIPE_GAP | 150 | vertical gap between top and bottom pipe
PIPE_SPEED | 3 | pixels per frame the pipes move left
SPAWN_INTERVAL | 90 | frames between new pipes


<h2>Rules</h2>
<ul>
<li>Each frame: the bird's velocity increases by gravity, then its position updates.</li>
<li>A flap sets the velocity to <code>FLAP_STRENGTH</code>.</li>
<li>A new pipe spawns every 90 frames at the right edge. <code>gap_y</code> (top edge of the gap) is random between 100 and <code>SCREEN_HEIGHT - 100 - PIPE_GAP</code>.</li>
<li><strong>Score</strong> +1 when a pipe's right edge passes the bird.</li>
<li><strong>Game over</strong> when the bird touches a pipe, the ceiling or the floor.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>