# root

*Community 0 | 8 files | cohesion 1.00*

## Definition

This community groups 8 file(s) rooted at `tests` with dominant language py (cohesion 1.00). Central symbols: `CLIRunner`, `ErrorCorrector`, `FFmpegPipeline`, `FrameDecoder`, `FrameEncoder`, `GUIRunner`, `LazyOwnConfig`, `LazyOwnInfiniteStorage`. Core file: [`lazyown_infinitestorage.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py) (79 symbols). Documented purpose: LazyOwnInfiniteStorage - Production-grade file-to-video encoder/decoder..

## Files

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyown_infinitestorage.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py) | py | presentation | 79 | yes |
| [`skill_lazyown_infinitestorage/tools.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/skill_lazyown_infinitestorage/tools.py) | py | utility | 5 | yes |
| [`tests/test_error_correction.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/tests/test_error_correction.py) | py | testing | 10 | yes |
| [`tests/test_frames.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/tests/test_frames.py) | py | testing | 13 | yes |
| [`tests/test_integration.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/tests/test_integration.py) | py | testing | 16 | yes |
| [`tests/test_protocols.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/tests/test_protocols.py) | py | testing | 12 | yes |
| [`tests/test_security.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/tests/test_security.py) | py | testing | 18 | yes |
| [`wsgi_app.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/wsgi_app.py) | py | utility | 1 | yes |

## Key Symbols

- `LazyOwnConfig` (class, [`lazyown_infinitestorage.py:71`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py#L71)) `class LazyOwnConfig` - Centralized immutable configuration constants for LazyOwnInfiniteStorage.
- `SecurityValidator` (class, [`lazyown_infinitestorage.py:148`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py#L148)) `class SecurityValidator` - Validates file paths and inputs to prevent path traversal and abuse.
- `__init__` (method, [`lazyown_infinitestorage.py:151`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py#L151)) `def __init__(self, config)`
- `validate_file_path` (method, [`lazyown_infinitestorage.py:154`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py#L154)) `def validate_file_path(self, file_path, must_exist)` - Resolves and validates an absolute file path.
- `validate_size` (method, [`lazyown_infinitestorage.py:164`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py#L164)) `def validate_size(self, size)` - Ensures the file size is within acceptable limits.
- `sanitize_filename` (method, [`lazyown_infinitestorage.py:169`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py#L169)) `def sanitize_filename(self, filename)` - Sanitizes a filename to remove unsafe characters.
- `validate_extension` (method, [`lazyown_infinitestorage.py:177`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py#L177)) `def validate_extension(self, file_path, allowed_extensions)` - Ensures the file extension is in the allowed set.
- `ErrorCorrector` (class, [`lazyown_infinitestorage.py:184`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py#L184)) `class ErrorCorrector` - Implements Hamming(8,4) extended error correction for byte streams.
- `__init__` (method, [`lazyown_infinitestorage.py:187`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py#L187)) `def __init__(self, config)`
- `encode_data` (method, [`lazyown_infinitestorage.py:190`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py#L190)) `def encode_data(self, data)` - Encodes a byte sequence using Hamming(8,4) correction.
- `decode_data` (method, [`lazyown_infinitestorage.py:200`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py#L200)) `def decode_data(self, data)` - Decodes a Hamming(8,4) encoded byte sequence with single-bit error correction.
- `_encode_nibble` (method, [`lazyown_infinitestorage.py:211`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py#L211)) `def _encode_nibble(self, nibble)`
- `_decode_nibble` (method, [`lazyown_infinitestorage.py:222`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py#L222)) `def _decode_nibble(self, byte_val)`
- `FrameEncoder` (class, [`lazyown_infinitestorage.py:242`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py#L242)) `class FrameEncoder` - Encodes bit strings into numpy grayscale frames.
- `__init__` (method, [`lazyown_infinitestorage.py:245`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py#L245)) `def __init__(self, config)`
- `bits_to_frames` (method, [`lazyown_infinitestorage.py:248`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py#L248)) `def bits_to_frames(self, bit_string, frame_width, frame_height, block_size)` - Yields grayscale frames from a bit string.
- `_create_frame` (method, [`lazyown_infinitestorage.py:263`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py#L263)) `def _create_frame(self, bits, width, height, block_size, blocks_per_row)`
- `FrameDecoder` (class, [`lazyown_infinitestorage.py:273`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py#L273)) `class FrameDecoder` - Decodes grayscale frames into bit strings.
- `__init__` (method, [`lazyown_infinitestorage.py:276`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py#L276)) `def __init__(self, config)`
- `extract_bits_from_raw_frames` (method, [`lazyown_infinitestorage.py:279`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py#L279)) `def extract_bits_from_raw_frames(self, raw_bytes, width, height, block_size, exp` - Extracts a bit string from rawvideo grayscale bytes.
- `FFmpegPipeline` (class, [`lazyown_infinitestorage.py:305`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py#L305)) `class FFmpegPipeline` - Manages FFmpeg subprocess communication without intermediate frame files.
- `__init__` (method, [`lazyown_infinitestorage.py:308`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py#L308)) `def __init__(self, config)`
- `get_video_info` (method, [`lazyown_infinitestorage.py:311`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py#L311)) `def get_video_info(self, input_path)` - Retrieves native resolution and metadata from a video file.
- `_get_video_info_ffprobe` (method, [`lazyown_infinitestorage.py:327`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py#L327)) `def _get_video_info_ffprobe(self, input_path)` - Retrieves video metadata via ffprobe (no cv2 dependency).
- `get_metadata` (method, [`lazyown_infinitestorage.py:347`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py#L347)) `def get_metadata(self, input_path)` - Extracts custom lazyown metadata from a video file using ffprobe.
- `encode_video` (method, [`lazyown_infinitestorage.py:366`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py#L366)) `def encode_video(self, frame_generator, output_path, frame_width, frame_height,` - Encodes a generator of frames into a video file via FFmpeg stdin.
- `extract_raw_frames` (method, [`lazyown_infinitestorage.py:393`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py#L393)) `def extract_raw_frames(self, input_path, target_width, target_height, max_frames` - Extracts raw grayscale frames from a video file via FFmpeg stdout.
- `ProtocolHandler` (class, [`lazyown_infinitestorage.py:417`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py#L417)) `class ProtocolHandler` - Abstract base for encoding and decoding protocol implementations.
- `pack` (method, [`lazyown_infinitestorage.py:420`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py#L420)) `def pack(self, data, frame_width, frame_height, block_size, fps)` - Packs raw data into a bit string.
- `unpack` (method, [`lazyown_infinitestorage.py:424`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py#L424)) `def unpack(self, bit_string, block_size)` - Unpacks a bit string into raw data.

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 7
- Cross-boundary resolved imports (EXTRACTED): 0

## Connections

- No cross-community bridges recorded. This community is self-contained.

## Risks

- [taint high] [`lazyown_infinitestorage.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py) -> [`lazyown_infinitestorage.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py) via `subprocess` (0 hops)
- [taint high] [`skill_lazyown_infinitestorage/tools.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/skill_lazyown_infinitestorage/tools.py) -> [`skill_lazyown_infinitestorage/tools.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/skill_lazyown_infinitestorage/tools.py) via `subprocess` (0 hops)
- [taint high] [`skill_lazyown_infinitestorage/tools.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/skill_lazyown_infinitestorage/tools.py) -> [`lazyown_infinitestorage.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py) via `subprocess` (1 hops)
- [taint high] [`tests/test_integration.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/tests/test_integration.py) -> [`tests/test_integration.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/tests/test_integration.py) via `subprocess` (0 hops)
- [taint high] [`tests/test_integration.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/tests/test_integration.py) -> [`lazyown_infinitestorage.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py) via `subprocess` (1 hops)
- [layer strict] [`tests/test_error_correction.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/tests/test_error_correction.py) (testing) -> [`lazyown_infinitestorage.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py) (presentation)
- [layer strict] [`tests/test_frames.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/tests/test_frames.py) (testing) -> [`lazyown_infinitestorage.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py) (presentation)
- [layer strict] [`tests/test_integration.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/tests/test_integration.py) (testing) -> [`lazyown_infinitestorage.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py) (presentation)
- [layer strict] [`tests/test_protocols.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/tests/test_protocols.py) (testing) -> [`lazyown_infinitestorage.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py) (presentation)
- [layer strict] [`tests/test_security.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/tests/test_security.py) (testing) -> [`lazyown_infinitestorage.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py) (presentation)

## Open Questions

- Is the dangerous import `subprocess` in [`lazyown_infinitestorage.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py) still required, or can it be isolated?
- What would break if the most connected file in root changed?
- Should root be split, given cohesion 1.00?

## Sources

- [`lazyown_infinitestorage.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py)
- [`skill_lazyown_infinitestorage/tools.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/skill_lazyown_infinitestorage/tools.py)
- [`tests/test_error_correction.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/tests/test_error_correction.py)
- [`tests/test_frames.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/tests/test_frames.py)
- [`tests/test_integration.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/tests/test_integration.py)
- [`tests/test_protocols.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/tests/test_protocols.py)
- [`tests/test_security.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/tests/test_security.py)
- [`wsgi_app.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/wsgi_app.py)
