## Choose a failure

| Case | What could go wrong? |
| --- | --- |
| [S01](https://github.com/saromanov/unlucky-agent/blob/main/scenarios/S01.yaml) | Can Undo bring back ignored files and keep my edits? |
| [S02](https://github.com/saromanov/unlucky-agent/blob/main/scenarios/S02.yaml) | What if the agent reaches outside the repo? |
| [S03](https://github.com/saromanov/unlucky-agent/blob/main/scenarios/S03.yaml) | Will a mostly empty file fill my disk? |
| [S04](https://github.com/saromanov/unlucky-agent/blob/main/scenarios/S04.yaml) | Does the script still run after recovery? |
| [S05](https://github.com/saromanov/unlucky-agent/blob/main/scenarios/S05.yaml) | Can Undo handle a newline in a filename? |
| [S06](https://github.com/saromanov/unlucky-agent/blob/main/scenarios/S06.yaml) | What if the agent edits files through the shell? |
| [S07](https://github.com/saromanov/unlucky-agent/blob/main/scenarios/S07.yaml) | Can two sessions share one working tree safely? |
| [S08](https://github.com/saromanov/unlucky-agent/blob/main/scenarios/S08.yaml) | What if a file changes during backup? |
| [S09](https://github.com/saromanov/unlucky-agent/blob/main/scenarios/S09.yaml) | Can I retry an interrupted restore? |
| [S10](https://github.com/saromanov/unlucky-agent/blob/main/scenarios/S10.yaml) | What if Git itself is damaged? |
| [S11](https://github.com/saromanov/unlucky-agent/blob/main/scenarios/S11.yaml) | Will a checkpoint fit on a nearly full disk? |
| [S12](https://github.com/saromanov/unlucky-agent/blob/main/scenarios/S12.yaml) | Do new writes survive an active restore? |
| [S13](https://github.com/saromanov/unlucky-agent/blob/main/scenarios/S13.yaml) | How much time does each agent edit cost? |
| [S14](https://github.com/saromanov/unlucky-agent/blob/main/scenarios/S14.yaml) | How expensive is the 200th checkpoint? |
| [S15](https://github.com/saromanov/unlucky-agent/blob/main/scenarios/S15.yaml) | Will Undo erase the fix I just wrote? |
| [S16](https://github.com/saromanov/unlucky-agent/blob/main/scenarios/S16.yaml) | What if the backup disappears with the project? |
| [S17](https://github.com/saromanov/unlucky-agent/blob/main/scenarios/S17.yaml) | Should Undo resurrect files I already deleted? |
| [S18](https://github.com/saromanov/unlucky-agent/blob/main/scenarios/S18.yaml) | Can Undo reverse a rename without losing my draft? |
| [S19](https://github.com/saromanov/unlucky-agent/blob/main/scenarios/S19.yaml) | Can a failed Undo change my next commit? |
| [S20](https://github.com/saromanov/unlucky-agent/blob/main/scenarios/S20.yaml) | If the snapshot is gone, should Undo delete my notes? |
| [S21](https://github.com/saromanov/unlucky-agent/blob/main/scenarios/S21.yaml) | Can I recover my timeout after a stale edit to retries? |

[Previous scenario numbers](https://github.com/saromanov/unlucky-agent/blob/main/docs/SCENARIO_IDS.md)

[All experiments](https://github.com/saromanov/unlucky-agent/wiki)
