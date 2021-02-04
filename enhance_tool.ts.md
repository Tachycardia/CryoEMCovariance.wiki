## EnhanceToolView

Extends BoxSelectToolView. Overrides the PanEvent handling native to BoxSelectToolView such that EnhanceToolView has the exact same function as BoxSelectToolView without the gray overlay obscuring non-select parts.

## EnhanceTool

Extends [BoxSelectTool](https://docs.bokeh.org/en/latest/_modules/bokeh/models/tools.html#BoxSelectTool).

Tool intended to be used to make a rectangular regional selection on a Plot, returning a SelectionGeometryEvent similar to BoxSelectTool, but lacks the gray overlay that obscures unselected regions of the plot. EnhanceTool achieves this by using EnhanceToolView in place of BoxSelectToolView which acts the only real difference between EnhanceTool and BoxSelectTool.