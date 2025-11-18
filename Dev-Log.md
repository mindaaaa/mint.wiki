```js
import { ComponentType } from 'react';
import { useWindowStore } from '@/store/windowStore';
import { WindowApplication } from '@/types/window';
import { TerminalApp } from '@/components/terminal/TerminalApp';

export interface GuiEvent {
	status: number;
	type: 'WINDOW_CREATE' | 'WINDOW_UPDATE' | 'WINDOW_CLOSE' | 'SYSTEM_SHUTDOWN';
	data: {
		windowId?: string;
		title?: string;
		x?: number;
		y?: number;
		width?: number;
		height?: number;
		zIndex?: number;
		username?: string;
		timestamp?: number;
	};
}

/**
 * title 기반으로 React Component를 동적으로 생성하여 반환하는 함수
 * @param title 윈도우 제목
 * @returns 해당하는 React Component
 */
const getContentComponent = (title: string): ComponentType<WindowApplication> => {
	const titleLowerCase = title.toLowerCase();
	const componentMap: Record<string, ComponentType<WindowApplication>> = {
		terminal: TerminalApp,
	};

	return componentMap[titleLowerCase] || TerminalApp;
};

/**
 * SSE에서 받은 GUI 이벤트를 처리해 windowStore를 업데이트하는 함수
 * @param event SSE에서 받은 GUI 이벤트
 */
export function handleGuiEvent(event: GuiEvent): void {
	const { createWindow, closeWindow, focusWindow, moveWindow, resizeWindow } = useWindowStore.getState();

	switch (event.type) {
		case 'WINDOW_CREATE': {
			const { windowId, title, x, y, width, height, zIndex } = event.data;
			if (
				!windowId ||
				!title ||
				x === undefined ||
				y === undefined ||
				width === undefined ||
				height === undefined ||
				zIndex === undefined
			) {
				console.error('WINDOW_CREATE 이벤트 데이터 부족', event.data);
				return;
			}

			const contentComponent = getContentComponent(title);

			createWindow(windowId, title, x, y, contentComponent, width, height, zIndex);
			break;
		}

		case 'WINDOW_UPDATE': {
			const { windowId, x, y, width, height, zIndex } = event.data;
			if (!windowId) {
				console.error('WINDOW_UPDATE 이벤트 데이터 부족', event.data);
				return;
			}

			if (x !== undefined && y !== undefined) {
				moveWindow(windowId, x, y);
			}

			if (width !== undefined && height !== undefined) {
				resizeWindow(windowId, width, height);
			}

			if (zIndex !== undefined) {
				focusWindow(windowId);
			}
			break;
		}

		case 'WINDOW_CLOSE': {
			const { windowId } = event.data;

			if (!windowId) {
				console.error('WINDOW_CLOSE 이벤트 데이터 부족', event.data);
				return;
			}

			closeWindow(windowId);
			break;
		}

		case 'SYSTEM_SHUTDOWN': {
			const { username, timestamp } = event.data;
			console.log(`[${timestamp}] ${username}님이 시스템을 종료했습니다.`);

			const { windows } = useWindowStore.getState();
			windows.forEach((window) => closeWindow(window.id));
			break;
		}

		default: {
			console.warn('알 수 없는 GUI 이벤트 타입', event.type);
			break;
		}
	}
}
```