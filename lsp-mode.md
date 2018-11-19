The following hydra works for any major mode using LSP, regardless of language. It does call out to another hydra I have in my config (hydra-flycheck, which I found on the hydra github wiki), so you'll want to change that, maybe add flycheck features directly under that column.

`(major-mode-hydra-bind typescript-mode "Buffer"
  ("d" lsp-describe-thing-at-point)
  ("bf" lsp-format-buffer)
  ("i" lsp-info-under-point)
  ("m" lsp-ui-imenu)
  ("q" nil "quit"))
(major-mode-hydra-bind typescript-mode "Errors"
  ("e" hydra-flycheck/body)
  ("lf" lsp-ui-flycheck-list))
(major-mode-hydra-bind typescript-mode "Refactor"
  ("rs" lsp-rename))
(major-mode-hydra-bind typescript-mode "Find"
  ("fd" lsp-ui-peek-find-definitions)
  ("fi" lsp-ui-peek-find-implementation)
  ("fr" lsp-ui-peek-find-references)
  ("fs" lsp-ui-peek-find-workspace-symbol))
(major-mode-hydra-bind typescript-mode "Go-to/Jump"
  ("gi" lsp-goto-implementation)
  ("gt" lsp-goto-type-definition)
  ("jn" lsp-ui-peek-jump-forward)
  ("jp" lsp-ui-peek-jump-backward))`

