python evaluate.py -h
```python
usage: evaluate.py [-h] --input-pgn INPUT_PGN [--output-pgn OUTPUT_PGN] --engine-file ENGINE_FILE [--movetime-ms MOVETIME_MS] [--depth DEPTH] [--min-move MIN_MOVE] [--engine-options ENGINE_OPTIONS]
                                        [--output-eval-file OUTPUT_EVAL_FILE] [-v]

Read games in pgn file and save its analysis.

optional arguments:
  -h, --help            show this help message and exit
  --input-pgn INPUT_PGN
                        Input pgn filename (required).
  --output-pgn OUTPUT_PGN
                        Output filename (not required), default is out_<input_pgn>.
  --engine-file ENGINE_FILE
                        Input engine filename (required). Example:
                        --engine-file "c:/chess/engines/stockfish/sf12.exe"
  --movetime-ms MOVETIME_MS
                        Input engine analysis time in milliseconds or ms (not required), default=60000 or 60sec.
  --depth DEPTH         Input engine analysis depth (not required), default=1000.
  --min-move MIN_MOVE   The minimum move number to start the analysis (not required), default=1.
  --engine-options ENGINE_OPTIONS
                        Input engine options (not required), engine default options will be used. Example:
                        --engine-options "{'Threads': 2, 'Hash': 128}" or
                        --engine-options "{'Threads': 2, 'SyzygyPath': 'F:/Chess/EGTB/syzygy_3456'}" or
                        --engine-options "{'Backend': 'cudnn-fp16'}"
  --output-eval-file OUTPUT_EVAL_FILE
                        The file in csv format where the analysis will be saved (not required), default=human_eval.csv.
  -v, --version         show program's version number and exit

Chess Positions Evaluator v1.0.0
```